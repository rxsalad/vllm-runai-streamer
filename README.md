# vLLM Model Streamer Benchmark on DigitalOcean Spaces

This repo benchmarks [Run:ai Model Streamer](https://github.com/run-ai/runai-model-streamer) + [vLLM](https://docs.vllm.ai/en/stable/models/extensions/runai_model_streamer/) streaming model weights directly from **DigitalOcean Spaces** (S3-compatible object storage) into GPU memory, under 1–20 concurrent vLLM instances.

> 📊 **Full analysis with raw data and charts: [`analysis_20260307.ipynb`](analysis_20260307.ipynb)** · [简体中文 (README-CN.md)](README-CN.md)

## Key Conclusions

- **Single-client download throughput**: ~**47 Gb/s** (≈ 5.5 GiB/s).
- **Aggregated throughput at 20 concurrent clients**: more than **280 Gb/s** (~32 GiB/s).
- **Supported concurrent clients**: up to **20** (with headroom reserved for bursts).
- **Adoption cost**: minimal — only startup parameters and environment variables; no VPC required.
- **Cost effectiveness**: low-cost object storage for model weights instead of per-node disks or image bloat.
- Per-client throughput degrades gracefully with concurrency (5.5 → 1.64 GiB/s), but aggregate throughput still scales.

## Key Data (210 successful downloads, all `state=success`)

| Concurrent clients | Avg streaming time (s) | Avg total startup (s) | Avg per-client throughput (GiB/s) | Aggregated (Gb/s) |
|---|---|---|---|---|
| 1  | 24.0  | 130.0 | 5.50 | ~47 |
| 5  | 46.2  | 150.0 | 2.86 | ~122 |
| 10 | 58.0  | 162.5 | 2.27 | ~194 |
| 20 | 79.8  | 183.0 | 1.64 | ~282 |

- Total data transferred: ~**30 TB** (210 × 131.4 GiB Llama-3.1-70B).
- Total requests: >**3.7 million** HTTP requests; only **194 HTTP 503** errors (~0.005%).

## How It Works

The streamer calls `S3:ListObjects`, then `S3:HeadObject` per object, then downloads weights via `S3:GetObject` with HTTP Range Requests over HTTP/2. A single vLLM instance with `concurrency=8`, `memory_limit=2.5 GiB`, `chunk_size=8 MiB` generates **320+ requests per second**; streaming the 70B model issues ~17,500 requests. These parameters should be tuned to avoid overloading the object storage (503 rejections + retries can collapse throughput).

### Example: stream and serve Llama 70B from DO Spaces

```bash
AWS_ENDPOINT_URL=https://atl1.digitaloceanspaces.com \
AWS_ACCESS_KEY_ID=************ \
AWS_SECRET_ACCESS_KEY=************ \
RUNAI_STREAMER_S3_USE_VIRTUAL_ADDRESSING=0 \
AWS_EC2_METADATA_DISABLED=true \
vllm serve s3://rs-high-perf-bucket/models/Llama-3.1-70B-Instruct \
  --load-format runai_streamer \
  --model-loader-extra-config '{"concurrency":8, "memory_limit":2684354560}' \
  --served-model-name meta-llama/Llama-3.1-70B-Instruct
```

## Test Setup

- A high-performance DO Spaces bucket in the **ATL1** region, with Llama-3.1-70B (131.4 GiB) preloaded.
- A DOKS cluster with **20 × 1-GPU AMD MI325x** worker nodes; streamer configured with 8 sessions / 2.5 GiB memory limit / 8 MiB chunk size.
- The benchmarker container ([`benchmarker/`](benchmarker/)) collects streaming time, throughput, and startup time into MongoDB, exported to [`llama_70b_vllm_model_streamer_20260307.csv`](llama_70b_vllm_model_streamer_20260307.csv); full analysis is in [`analysis_20260307.ipynb`](analysis_20260307.ipynb).
- K8s manifests: [`model-streamer-benchmarker.yaml`](model-streamer-benchmarker.yaml) (benchmarker), [`streamer-models-pod.yaml`](streamer-models-pod.yaml) (streamer pod), [`rclone-upload-models-do-spaces.yaml`](rclone-upload-models-do-spaces.yaml) (upload models to Spaces). All credentials in the manifests are redacted placeholders.

## Charts

Throughput across 1–20 clients: per-client 14.09–47.24 Gb/s; aggregated 47.24–281.75 Gb/s.

| | |
|---|---|
| ![throughput](images/collected_throughput.png) | ![time](images/collected_time.png) |
| ![rps](images/rps.png) | ![throughput](images/throughput.png) |

More: [`images/stats1.png`](images/stats1.png), [`images/stats2.png`](images/stats2.png), and the [notebook](analysis_20260307.ipynb).

