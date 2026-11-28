# vLLM Model Streamer 在 DigitalOcean Spaces 上的基准测试

本仓库测试 [Run:ai Model Streamer](https://github.com/run-ai/runai-model-streamer) + [vLLM](https://docs.vllm.ai/en/stable/models/extensions/runai_model_streamer/) 从 **DigitalOcean Spaces**（S3 兼容对象存储）直接流式加载模型权重到 GPU 显存，并发规模为 1–20 个 vLLM 实例。

> 📊 **完整分析与原始数据、图表：[`analysis_20260307.ipynb`](analysis_20260307.ipynb)** · [English (README.md)](README.md)

## 关键结论

- **单客户端下载吞吐量**：约 **47 Gb/s**（≈ 5.5 GiB/s）。
- **20 并发客户端聚合吞吐量**：超过 **280 Gb/s**（约 32 GiB/s）。
- **可支持的并发客户端数**：最多 **20** 个（并预留了应对突发流量的余量）。
- **改造成本低**：仅需调整启动参数和环境变量，不依赖 VPC。
- **成本效益**：用低成本对象存储存放模型权重，免去每节点磁盘或镜像膨胀。
- 单客户端吞吐随并发增加平滑下降（5.5 → 1.64 GiB/s），但聚合吞吐仍持续提升。

## 关键数据（210 次下载全部成功）

| 并发客户端数 | 平均流式加载时间 (s) | 平均启动时间 (s) | 平均单客户端吞吐 (GiB/s) | 聚合吞吐 (Gb/s) |
|---|---|---|---|---|
| 1  | 24.0  | 130.0 | 5.50 | ~47 |
| 5  | 46.2  | 150.0 | 2.86 | ~122 |
| 10 | 58.0  | 162.5 | 2.27 | ~194 |
| 20 | 79.8  | 183.0 | 1.64 | ~282 |

- 总传输数据量：约 **30 TB**（210 × 131.4 GiB 的 Llama-3.1-70B）。
- 总请求数：超过 **370 万** 个 HTTP 请求，仅 **194 个** HTTP 503 错误（约 0.005%）。

## 工作原理

Streamer 先调用 `S3:ListObjects`，再对每个对象调用 `S3:HeadObject`，最后通过 HTTP/2 的 `S3:GetObject` Range Request 并发下载权重。单实例在 `concurrency=8`、`memory_limit=2.5 GiB`、`chunk_size=8 MiB` 下每秒可产生 **320+ 个请求**；流式加载 70B 模型约发出 1.75 万个请求。需要合理调参，避免打垮对象存储（503 拒绝 + 重试会导致吞吐骤降甚至失败）。

## 测试环境

- DO Spaces **ATL1** 区域高性能 bucket，预置 Llama-3.1-70B（131.4 GiB）。
- DOKS 集群，**20 台 1-GPU AMD MI325x** 工作节点；streamer 配置 8 会话 / 2.5 GiB 内存上限 / 8 MiB 分块。
- 基准测试容器（[`benchmarker/`](benchmarker/)）采集流式时间、吞吐与启动时间并存入 MongoDB，导出为 [`llama_70b_vllm_model_streamer_20260307.csv`](llama_70b_vllm_model_streamer_20260307.csv)；完整分析见 [`analysis_20260307.ipynb`](analysis_20260307.ipynb)。
- K8s 清单：[`model-streamer-benchmarker.yaml`](model-streamer-benchmarker.yaml)、[`streamer-models-pod.yaml`](streamer-models-pod.yaml)、[`rclone-upload-models-do-spaces.yaml`](rclone-upload-models-do-spaces.yaml)。清单中的凭据均已脱敏为占位符。
