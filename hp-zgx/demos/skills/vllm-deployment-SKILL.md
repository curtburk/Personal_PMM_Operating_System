---
name: vllm-deployment
description: Deploy, configure, and tune vLLM on the HP ZGX Nano (ARM64/linux). Use this skill whenever the user asks to set up vLLM, configure inference, optimize throughput or latency, troubleshoot vLLM on the Nano, or tune vLLM parameters. Also use when the user asks about model serving, inference engine configuration, or running vllm-tuner. Always use this skill for any vLLM deployment or optimization task.
---

# vLLM Deployment Skill — HP ZGX Nano (ARM64)

## Purpose
Deploy and tune vLLM on the HP ZGX Nano for demo and production inference workloads. vLLM is the committed inference engine — do not suggest llama-cpp-python or other alternatives unless vLLM explicitly cannot support the target model or configuration.

---

## Platform Constraints — Read First

All vLLM work targets the ZGX Nano unless stated otherwise:

- **Architecture**: ARM64 (`linux/arm64`) — always verify image and wheel compatibility before installing
- **Memory**: 128GB unified memory (CPU and GPU share the same pool via NVLink-C2C)
- **GPU memory utilization hard cap: 0.80** — do not exceed this in any configuration, tuning run, or search space. 92%+ causes multiprocessing conflicts. This overrides vLLM's default of 0.90.
- **Single GPU** — tensor parallelism (`tensor_parallel_size > 1`) does not apply unless explicitly deploying across multiple Nano units
- **OS**: Linux, ARM64

---

## Installation

Use `uv` for environment management — faster and cleaner than pip for vLLM's dependency chain.

```bash
# Create environment
uv venv --seed --python 3.10
source .venv/bin/activate

# Install vLLM
uv pip install vllm --torch-backend=auto
```

Verify ARM64 compatibility before installing any vLLM version — check the vLLM release notes for ARM64 support status. If a wheel is not available for ARM64, build from source rather than using an incompatible binary.

---

## Baseline Configuration

Start every deployment with these verified-safe settings for the ZGX Nano, then tune from here.

```python
from vllm import LLM, SamplingParams

llm = LLM(
    model="your-model-path-or-hf-id",
    gpu_memory_utilization=0.80,   # Hard cap — do not raise above this
    max_num_seqs=32,               # Starting point; tune based on workload
    max_num_batched_tokens=8192,   # Starting point; tune based on context length
    dtype="auto",                  # Let vLLM select based on model config
    quantization="awq",            # AWQ preferred; remove if model is not quantized
)

sampling_params = SamplingParams(
    temperature=0.7,
    max_tokens=512,
)
```

### Serving via API
```bash
vllm serve your-model-id \
  --gpu-memory-utilization 0.80 \
  --max-num-seqs 32 \
  --max-num-batched-tokens 8192 \
  --port 8000 \
  --host 0.0.0.0
```

---

## Model Selection

- **Sweet spot**: 25-40B parameters for production demo workloads on the Nano
- **Preferred models**: Qwen2.5-32B, Mixtral-8x7B, Qwen3-14B-AWQ
- **Quantization**: AWQ preferred — better accuracy-per-byte than GPTQ at these model sizes
- **FP4 capable**: ZGX Nano (GB10) supports FP4 — use where available for maximum throughput
- **Memory headroom**: AWQ quantized 30-40B models fit comfortably within 128GB with room for KV cache at the 0.80 utilization cap

---

## Key Tuning Parameters

These are the levers that matter most on the ZGX Nano. Understand each before running vllm-tuner.

| Parameter | vLLM Default | ZGX Nano Starting Point | Notes |
|---|---|---|---|
| `gpu_memory_utilization` | 0.90 | **0.80 (hard cap)** | Never raise above 0.80 |
| `max_num_seqs` | 256 | 32 | Max concurrent sequences; reduce if OOM |
| `max_num_batched_tokens` | auto | 8192 | Total tokens across all sequences in a batch |
| `max_model_len` | model default | match use case | Longer = larger KV cache = less concurrency headroom |
| `tensor_parallel_size` | 1 | 1 | Single GPU — do not change |
| `quantization` | none | awq | Always specify if model is quantized |

### KV cache and concurrency
KV cache grows with context length and number of concurrent sequences. On the Nano's unified memory, long contexts and high `max_num_seqs` compete for the same pool. If preemption warnings appear in vLLM logs, reduce `max_num_seqs` or `max_model_len` before touching `gpu_memory_utilization`.

### Performance targets for demos
- English responses: < 3 seconds
- Multilingual responses: < 5 seconds
- If targets are not met: tune `max_num_batched_tokens` first, then `max_num_seqs`

---

## vllm-tuner Integration

**Repo**: `https://github.com/jranaraki/vllm-tuner`

Uses Bayesian optimization (Optuna) to tune `batch_size`, `max_num_batched_tokens`, `max_num_seqs`, and `gpu_memory_utilization` across multiple trials, monitoring real GPU metrics and parsing vLLM logs for KV cache utilization and preemption tracking. Outputs interactive HTML reports with trial progression and Pareto front visualization.

This is a new project (v0.1.0, 2026). Validate tuning results manually before applying to production demos — verify the output `best_config.yaml` does not violate the 0.80 GPU utilization cap before deploying.

### Installation
```bash
uv pip install git+https://github.com/jranaraki/vllm-tuner
```

### ZGX Nano YAML config template

Save as `configs/zgx-nano.yaml`. Always start from this — never run vllm-tuner on the Nano with the default `__default.yaml__` without first overriding `gpu_memory_utilization` max.

```yaml
objectives:
  throughput: 60    # Primary goal for demo workloads
  latency: 30       # Secondary — sub-3s target for English responses
  memory: 10        # Lower weight; memory managed by hard cap above

search_space:
  batch_size: [1, 64]
  gpu_memory_utilization: [0.65, 0.80]   # HARD CAP: never set max above 0.80
  tensor_parallel_size: [1, 1]           # Single GPU — lock to 1
  max_num_seqs: [8, 64]
  max_num_batched_tokens: [2048, 16384]

workload:
  dataset_name: "tatsu-lab/alpaca"       # Replace with dataset matching your demo workload
  sample_size: 100
  concurrent_requests: 10
```

### Running a study
```bash
vllm-tuner tune --config configs/zgx-nano.yaml --study-name nano-qwen32b
```

### Output structure
```
studies/nano-qwen32b/
├── baseline/
│   ├── baseline_config.yaml
│   └── baseline_metrics.json
├── configs/
│   ├── best_config.json
│   └── best_config.yaml      <- Apply this to production — verify gpu_memory_utilization <= 0.80
└── optuna.db                 <- SQLite study DB; reuse for incremental runs

reports/nano-qwen32b/
└── report.html               <- Interactive Plotly report with Pareto front
```

### After a tuning run — verification steps
1. Open `studies/<study-name>/configs/best_config.yaml` — confirm `gpu_memory_utilization` is ≤ 0.80
2. Check the HTML report for preemption rate — high preemptions mean `max_num_seqs` was pushed too high for your context length
3. Re-run vllm-tuner when switching to a new model or significantly changing context length — optimal parameters are workload-specific
4. The `optuna.db` file persists study history — reuse it for incremental tuning runs rather than starting from scratch

---

## Docker Deployment

```dockerfile
FROM --platform=linux/arm64 python:3.10-slim

WORKDIR /app

# Install uv
RUN pip install uv --break-system-packages

# Install vLLM
RUN uv venv --seed --python 3.10 && \
    . .venv/bin/activate && \
    uv pip install vllm --torch-backend=auto

COPY requirements.txt .
RUN . .venv/bin/activate && uv pip install -r requirements.txt

COPY . .

# GPU utilization cap as environment variable — never override above 0.80
ENV GPU_MEMORY_UTILIZATION=0.80
ENV MAX_NUM_SEQS=32

CMD [".venv/bin/python", "server.py"]
```

```bash
# Build for ZGX Nano
docker build --platform linux/arm64 -t demo-name:v1 .

# Run with GPU access
docker run --gpus all \
  -p 8000:8000 \
  -e MODEL_PATH=/models/your-model \
  -v /path/to/models:/models \
  demo-name:v1
```

---

## Troubleshooting

**OOM / CUDA out of memory**
- Step down `gpu_memory_utilization` by 0.05 increments
- Reduce `max_num_seqs`
- Reduce `max_model_len`
- Do not raise `gpu_memory_utilization` above 0.80 as a fix — that causes multiprocessing conflicts

**High preemption rate in logs**
- `max_num_seqs` is too high for current context length and memory budget
- Reduce `max_num_seqs` or `max_model_len`

**Slow first response (cold start)**
- Always send a warmup request before presenting a demo
- Use `--preload-model` flag or an `/health` ping at container startup

**ARM64 wheel not available for target vLLM version**
- Check vLLM release notes for ARM64 support status
- Build from source: `uv pip install vllm --no-binary vllm`
- Pin to the most recent version with confirmed ARM64 support

**vllm-tuner producing configs with gpu_memory_utilization above 0.80**
- The search space upper bound in your YAML is wrong — verify `gpu_memory_utilization: [0.65, 0.80]`
- Never use `__default.yaml__` unmodified on the ZGX Nano

---

## Deployment Checklist

- [ ] `gpu_memory_utilization` set to 0.80 or below
- [ ] `tensor_parallel_size` = 1
- [ ] Model quantization format confirmed compatible with installed vLLM version
- [ ] Warmup request sent before demo starts
- [ ] Docker image built with `--platform linux/arm64`
- [ ] No hardcoded model paths or tokens in image layers — environment variables only
- [ ] If vllm-tuner was used: `best_config.yaml` reviewed and `gpu_memory_utilization` verified ≤ 0.80 before applying
