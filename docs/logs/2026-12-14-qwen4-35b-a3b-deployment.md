# DGX Spark 上的 Qwen4-35B-A3B 部署与验收

核验日期为 2026-12-14。Qwen4 已接管 Spark 的正式推理端口。

## 模型和运行时

Spark 使用 GB10 和 121 GiB 可见统一内存。现有 Nemotron、ASR 和 TTS 同时运行时，系统只剩约 11 GiB 可用内存。按 vLLM 的 GB10 配方选择官方 `Qwen/Qwen4-35B-A3B-FP8`，即 Qwen4-35B-A3B 的 FP8 权重。驱动实测为 R580，第一轮以微信文本和工具调用为目标。默认视觉 FlashAttention 路径有 R595 驱动要求。本机通过 TORCH_SDPA 启用了视觉。 [Qwen 官方 FP8 权重](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) · [vLLM GB10 配方](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B?hardware=dgx_spark_gb10)

沿用之前的 ModelScope 下载和 ARM64 Docker 部署流程。ModelScope 文件清单包含 55 个文件，合计 60,201,790,988 字节。下载保留分片以便续传，分片按仓库清单校验大小和 SHA-256，全部通过后才能启动。运行时固定到 vLLM Qwen4 的 ARM64 镜像清单摘要 `sha256:d835af2c76ac370346ada7d8e8e61152fbf0a401b03f7732be3039fb49951d67`。Spark 直连 Docker Hub 超时，改用镜像站拉取同一个固定摘要。镜像已经在 Spark 上通过 ARM64 架构检查、vLLM 参数检查与 CUDA 13.2 小算子测试。

## 启动和切换

1. 确认权重日志末尾出现 `DOWNLOAD VERIFIED`，并确认固定摘要的 ARM64 镜像已拉取。
2. 保留 ASR 和 TTS。停止 Nemotron 后，在原有推理端口启动 Qwen4。初始配置为 65,536 token 上下文、最多 4 个正在处理的序列、FP8 KV 缓存和 Qwen4 工具解析。确认 `/v1/models` 返回 Qwen4，并验证普通中文回复、结构化工具调用和工具结果回填。生产参数使用 `--gpu-memory-utilization 0.66`、`--max-model-len 65536`、`--max-num-seqs 4`、`--mm-encoder-attn-backend TORCH_SDPA` 和 `--kv-cache-dtype fp8`。开启前缀缓存和 Qwen4 解析器，默认关闭推理输出。启用 MTP，每步预测 3 个 token。每请求最多 4 张图片，视频关闭。
3. 保留原容器供故障回退。Qwen4 同时提供标准名和旧模型名的兼容别名，供仍使用旧配置的调用方过渡。纯文本容器以 qwen4-text-backup 保留，当前使用视觉启动脚本。
4. 用 Hermes CLI 验证 agent 调用，再由测试微信号向 Bot 发一条带唯一标记的中文消息。只有收到微信回包并用服务日志确认该请求由 Qwen4 处理，才算微信端到端通过。

下载校验已完成。首次启动修正了 `--reasoning-effort-map` 不接受 `off` 作为键的问题。内存比例 `0.55` 时 KV 缓存预算不足，调为 `0.62` 后启动成功。16,384 token 配置已通过直接接口测试，但 Hermes 会拒绝低于 64,000 token 的模型，因此正式配置提高到 65,536。

## 吞吐基线

在 Spark 本机调用生产推理端口的 OpenAI 兼容流式接口。并发为 1，温度为 0，同一中文提示每档重复 3 次。以完成 token 数除以从发起请求到流结束的墙钟时间，包含首 token 等待。首 token 延迟从发起请求到首个可见输出或推理增量计算。

| 模型 | 128 token 中位数 | 256 token 中位数 | 512 token 中位数 | 512 token 首 token 延迟 |
| --- | ---: | ---: | ---: | ---: |
| Nemotron 3.5 Lightning 30B-A3B NVFP4 | 91.62 tok/s | 94.22 tok/s | 102.88 tok/s | 0.082 s（中位数） |
| Qwen4 FP8 纯文本，无 MTP | 30.47 tok/s | 30.72 tok/s | 30.42 tok/s | 0.138 s（中位数） |
| Qwen4 FP8 视觉 + MTP | 34.91 tok/s | 37.64 tok/s | 39.15 tok/s | 0.190 s（中位数） |

启用视觉和 MTP 后，单请求 512 token 的吞吐较 Qwen4 纯文本基线提升 28.7%，首 token 中位延迟增加 52 ms。四并发总吞吐为 92.51 tok/s，提升 6.4%。三轮复测与图片验证分开执行。

四并发场景使用四个不同的中文提示，同时请求，每个上限为 256 token，共测三轮。Nemotron 的三轮中位总吞吐为 221.91 tok/s，Qwen4 纯文本基线为 86.94 tok/s。纯文本基线在 512 token 单请求场景的吞吐低 70.4%，四并发总吞吐低 60.8%。

之前 Qwen3.6-35B-A3B NVFP4 的历史记录约为 65–75 tok/s，Qwen3.8-27B 混合量化约为 11.2 tok/s。两组数据可作背景，历史测试与这次的配置和请求不同。 [此前的吞吐复测](2026-09-09-qwen38-vs-qwen36-throughput-retest.md)

## 验收结果

- `/v1/models` 返回标准名 `qwen4-35b-a3b`，最大上下文为 65,536 token。Qwen4 容器在运行，Nemotron 容器已停止。旧模型名只保留为 Qwen4 的兼容别名。
- 无推理输出的中文回复、自动工具调用、JSON 参数和工具结果回填均通过。Hermes CLI 使用原有提供商配置成功返回测试代号。Hermes 网关服务保持 active。
- 正式推理、ASR、TTS 的三个健康检查均返回 HTTP 200。两张 512×256 测试图分别通过新旧模型名识别出蓝方红圆、绿方黄圆，端到端接口耗时分别为 0.510、0.394 秒。Hermes CLI 独立识别出绿色正方形和黄色圆形。
- Hermes 默认模型与自定义提供商均切换到 qwen4-35b-a3b，图片模式为 native。网关重启期间的自动通知遭 iLink 限流，随后微信适配器重新连接。微信客户端的实际消息收发待确认。Hermes CLI 已验证 Agent 到模型的调用，客户端验收还需确认 Bot 回包并关联服务日志。

在 Spark 上可通过 `docker logs --tail 100 vllm-qwen4-35b-a3b` 检查容器。可复用的启动脚本和同口径压测脚本分别为 `~/models/Scripts/start-qwen4-vision.sh`、`~/models/Scripts/bench-qwen4-comparison.py` 和 `~/models/Scripts/bench-qwen4-concurrency.py`。
