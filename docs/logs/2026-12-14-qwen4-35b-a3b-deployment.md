# DGX Spark 上的 Qwen4-35B-A3B 部署与验收

核验日期为 2026-12-14。本文记录当前进度，实测结果随验收更新。

## 模型和运行时

Spark 使用 GB10 和 121 GiB 可见统一内存。现有 Nemotron、ASR 和 TTS 同时运行时，系统只剩约 11 GiB 可用内存。按 vLLM 的 GB10 配方选择官方 `Qwen/Qwen4-35B-A3B-FP8`，即 Qwen4-35B-A3B 的 FP8 权重。驱动实测为 R580，第一轮以微信文本和工具调用为目标。官方配方对视觉编码器要求 R595 或更新版本。 [Qwen 官方 FP8 权重](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) · [vLLM GB10 配方](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B?hardware=dgx_spark_gb10)

沿用之前的 ModelScope 下载和 ARM64 Docker 部署流程。ModelScope 文件清单包含 55 个文件，合计 60,201,790,988 字节。下载保留分片以便续传，分片按仓库清单校验大小和 SHA-256，全部通过后才能启动。运行时计划固定到 vLLM Qwen4 的 ARM64 镜像清单摘要 `sha256:d835af2c76ac370346ada7d8e8e61152fbf0a401b03f7732be3039fb49951d67`。Spark 直连 Docker Hub 超时，下载改走镜像站。

## 启动和切换

1. 确认权重日志末尾出现 `DOWNLOAD VERIFIED`，并确认固定摘要的 ARM64 镜像已拉取。
2. 保留 ASR 和 TTS。在维护窗口停止 Nemotron，先在测试端口启动 Qwen4。初始目标为 16K 上下文、4 并发、FP8 KV 缓存和 Qwen4 工具解析。确认 `/v1/models` 返回 Qwen4，并验证普通中文回复、结构化工具调用和工具结果回填。
3. 在正式推理端口启动 Qwen4，保留原容器供故障回退。对仍引用旧模型名的调用方，可短期保留兼容别名。验收须同时核对返回的标准模型名、加载权重和所用容器。
4. 用 Hermes CLI 验证 agent 调用，再由测试微信号向 Bot 发一条带唯一标记的中文消息。只有收到微信回包并用服务日志确认该请求由 Qwen4 处理，才算微信端到端通过。

当前权重和运行时准备中，尚未切换模型或完成微信验收。

## 吞吐基线

在 Spark 本机调用生产推理端口的 OpenAI 兼容流式接口。并发为 1，温度为 0，同一中文提示每档重复 3 次。以完成 token 数除以从发起请求到流结束的墙钟时间，包含首 token 等待。首 token 延迟从发起请求到首个可见输出或推理增量计算。

| 模型 | 128 token 中位数 | 256 token 中位数 | 512 token 中位数 | 512 token 首 token 延迟 |
| --- | ---: | ---: | ---: | ---: |
| Nemotron 3.5 Lightning 30B-A3B NVFP4 | 91.62 tok/s | 94.22 tok/s | 102.88 tok/s | 0.082 s（中位数） |
| Qwen4-35B-A3B FP8 | 待测 | 待测 | 待测 | 待测 |

之前 Qwen3.6-35B-A3B NVFP4 的历史记录约为 65–75 tok/s，Qwen3.8-27B 混合量化约为 11.2 tok/s。两组数据可作背景，Qwen4 的提速比例应使用上表同口径实测值计算。 [此前的吞吐复测](2026-09-09-qwen38-vs-qwen36-throughput-retest.md)
