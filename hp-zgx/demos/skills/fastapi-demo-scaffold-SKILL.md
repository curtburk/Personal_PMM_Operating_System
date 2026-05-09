---
name: fastapi-demo-scaffold
description: Scaffold a complete FastAPI demo for the HP ZGX Nano. Use this skill whenever the user asks to build a new demo, create a new AI application, start a new project on the Nano, or set up a FastAPI backend. Produces the full directory structure, Dockerfile, docker-compose (if multi-service), .dockerignore, requirements.txt, FastAPI backend, HTML/JS frontend, and README with S.T.A.R. framing and exact deployment commands. Always use this skill when starting any new demo project.
---

# FastAPI Demo Scaffold Skill — HP ZGX Nano

## Purpose
Generate a complete, production-ready demo scaffold for the HP ZGX Nano. Every demo follows the same structure: FastAPI backend (accessible from Windows via Remote SSH or network), responsive single-file HTML/JS frontend, Docker deployment for ARM64, and a README with S.T.A.R. business value framing and exact deployment commands. Output should be runnable with zero additional setup beyond model download.

---

## Inputs Required

Gather before scaffolding. Ask if not provided:

- **Demo name**: short slug used for directory, Docker image tag, and README title (e.g., `polypharmacy-checker`, `consent-verification`)
- **Demo description**: one sentence — what it does and for whom
- **Target vertical**: which regulated industry this is for (Federal, healthcare, academic, manufacturing)
- **Model**: which model this demo uses (default: Qwen2.5-32B or Qwen3-14B-AWQ if not specified)
- **Number of services**: single service (FastAPI only) or multi-service (e.g., FastAPI + separate vLLM server + TTS)
- **Frontend type**: simple form input/output, chat interface, or dashboard
- **Key demo inputs/outputs**: what the user enters and what the app returns
- **S.T.A.R. context**: situation (the problem), task (what the demo solves), action (how it works), result (the measurable outcome)

---

## Directory Structure

### Single-service demo
```
demos/
└── [demo-name]/
    ├── src/
    │   ├── main.py              # FastAPI application — routing and inference logic together
    ├── models/                  # Downloaded HuggingFace model files (not committed to git)
    │   └── frontend/
    │       └── index.html       # Self-contained HTML/JS frontend
    ├── configs/
    │   └── zgx-nano.yaml        # vllm-tuner config (from vllm-deployment skill)
    ├── tests/
    │   └── test_main.py         # Basic endpoint tests
    ├── Dockerfile
    ├── .dockerignore
    ├── requirements.txt
    └── README.md
```

### Multi-service demo (use only when services are genuinely separate)
```
demos/
└── [demo-name]/
    ├── services/
    │   ├── api/                 # FastAPI service
    │   │   ├── main.py
    │   │   └── Dockerfile
    │   ├── frontend/            # If frontend is a separate service
    │   │   ├── index.html
    │   │   └── Dockerfile
    │   └── [other-service]/     # e.g., TTS, translation
    │       └── Dockerfile
    ├── configs/
    │   └── zgx-nano.yaml
    ├── tests/
    ├── docker-compose.yml
    ├── .dockerignore
    ├── requirements.txt         # Shared dependencies
    └── README.md
```

---

## File Templates

### `src/main.py` — FastAPI application (routing + inference)
```python
from fastapi import FastAPI, HTTPException
from fastapi.staticfiles import StaticFiles
from fastapi.responses import HTMLResponse
from pathlib import Path
from contextlib import asynccontextmanager
from vllm import LLM, SamplingParams
import logging
import os


# Configure logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# vLLM model — initialized at startup, shared across requests
llm: LLM | None = None
sampling_params = SamplingParams(temperature=0.7, max_tokens=512)


@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: load model once
    global llm
    model_path = os.environ.get("MODEL_PATH", "your-default-model-id")
    logger.info(f"Loading model from: {model_path}")
    llm = LLM(
        model=model_path,
        gpu_memory_utilization=float(os.environ.get("GPU_MEMORY_UTILIZATION", "0.80")),
        max_num_seqs=int(os.environ.get("MAX_NUM_SEQS", "32")),
        max_num_batched_tokens=int(os.environ.get("MAX_NUM_BATCHED_TOKENS", "8192")),
        dtype="auto",
        quantization="awq",  # Remove if model is not AWQ quantized
    )
    # Warmup — always run before accepting traffic
    logger.info("Sending warmup request...")
    llm.generate(["Warmup request."], sampling_params)
    logger.info("Model loaded and warmed up — ready for requests")
    yield
    # Shutdown
    logger.info("Shutting down")


app = FastAPI(
    title="[Demo Name]",
    description="[One-sentence description]",
    version="1.0.0",
    lifespan=lifespan,
)

# Serve frontend
app.mount("/static", StaticFiles(directory="src/frontend"), name="static")


@app.get("/", response_class=HTMLResponse)
async def root():
    """Serve the demo frontend."""
    return Path("src/frontend/index.html").read_text()


@app.get("/health")
async def health():
    """Health check — used by Docker and warmup scripts."""
    return {"status": "healthy", "model_loaded": llm is not None}


@app.post("/api/[endpoint]")
async def run_demo(request: DemoRequest):
    """Main demo endpoint — add inference logic here."""
    if llm is None:
        raise HTTPException(status_code=503, detail="Model not loaded")
    try:
        # Build prompt for this demo
        prompt = f"[Build your prompt from request fields here]"
        outputs = llm.generate([prompt], sampling_params)
        result = outputs[0].outputs[0].text.strip()
        return {"result": result}
    except Exception as e:
        logger.error(f"Inference error: {e}")
        raise HTTPException(status_code=500, detail=str(e))
```

### `Dockerfile`
```dockerfile
FROM --platform=linux/arm64 python:3.10-slim

WORKDIR /app

# Install uv for fast dependency management
RUN pip install uv --break-system-packages

# Install dependencies — copy requirements first for layer cache
COPY requirements.txt .
RUN uv venv --seed --python 3.10 && \
    . .venv/bin/activate && \
    uv pip install vllm --torch-backend=auto && \
    uv pip install -r requirements.txt

# Copy application code
COPY src/ ./src/

# GPU and inference settings — override at runtime, never hardcode
ENV GPU_MEMORY_UTILIZATION=0.80
ENV MAX_NUM_SEQS=32
ENV MAX_NUM_BATCHED_TOKENS=8192
ENV MODEL_PATH=""
ENV HOST=0.0.0.0
ENV PORT=8000

EXPOSE 8000

CMD [".venv/bin/uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### `docker-compose.yml` — multi-service only
```yaml
version: "3.9"

services:
  api:
    build:
      context: .
      dockerfile: services/api/Dockerfile
      platforms:
        - linux/arm64
    ports:
      - "8000:8000"
    environment:
      - GPU_MEMORY_UTILIZATION=0.80
      - MAX_NUM_SEQS=32
      - MODEL_PATH=${MODEL_PATH}
    volumes:
      - ${MODEL_DIR}:/models
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: unless-stopped

  # Add additional services here (e.g., TTS, translation)
  # Each service gets its own section following the same pattern
```

### `.dockerignore`
```
__pycache__
*.pyc
*.pyo
*.pyd
.Python
.git
.gitignore
.env
*.env
node_modules
.venv
venv
*.log
studies/
reports/
*.db
.DS_Store
models/
```

### `requirements.txt`
```
fastapi>=0.110.0
uvicorn[standard]>=0.27.0
pydantic>=2.0.0
python-multipart>=0.0.9
httpx>=0.27.0          # For async HTTP calls between services
# Add demo-specific dependencies below
```

---

## README Template

Every demo README uses the S.T.A.R. framework for business value framing, followed by exact deployment commands. No shortcuts on the deployment section — it must be copy-paste runnable.

```markdown
# [Demo Name]

> [One-sentence description of what the demo does and for whom]

---

## Business Value

**Situation**: [The problem this demo addresses — frame around the regulated industry pain point. 
Example: Healthcare teams working with sensitive patient data cannot use cloud-based AI APIs 
without triggering HIPAA compliance reviews for every experiment.]

**Task**: [What needs to happen to solve it. Example: Demonstrate that a clinically relevant 
AI application can run entirely on-premises with no data leaving the building.]

**Action**: [How the demo works technically, in plain language. Example: The application runs 
a quantized 14B parameter model locally on the HP ZGX Nano, accepting patient medication 
lists and returning drug interaction analysis in under 3 seconds — with no network calls.]

**Result**: [Measurable outcome. Example: Clinicians can run AI-assisted analysis on real 
patient data with zero compliance overhead, zero cloud cost, and sub-3-second response times.]

---

## Technical Stack

- **Inference**: vLLM with [model name]
- **Backend**: FastAPI
- **Deployment**: Docker (linux/arm64)
- **Platform**: HP ZGX Nano (NVIDIA GB10, 128GB unified memory)

---

## Requirements

- HP ZGX Nano with Docker and NVIDIA Container Toolkit installed
- Model downloaded to `/path/to/models/[model-name]`
- 128GB+ unified memory (ZGX Nano default)

---

## Quickstart

### 1. Clone and enter the demo directory
```bash
cd demos/[demo-name]
```

### 2. Download the model
```bash
huggingface-cli download [model-id] --local-dir /path/to/models/[model-name]
```

### 3. Build the Docker image
```bash
docker build --platform linux/arm64 -t [demo-name]:v1 .
```

### 4. Run the demo
```bash
docker run --gpus all \
  -p 8000:8000 \
  -e MODEL_PATH=/models/[model-name] \
  -v /path/to/models:/models \
  [demo-name]:v1
```

### 5. Open the demo
Navigate to `http://[zgx-nano-ip]:8000` from your Windows laptop.

---

## API Reference

### POST `/api/[endpoint]`
[Describe the endpoint inputs and outputs]

**Request:**
```json
{
  "input_text": "Your input here",
  "language": "en"
}
```

**Response:**
```json
{
  "result": "Model output here",
  "processing_time_ms": 1240.5
}
```

### GET `/health`
Returns `{"status": "healthy", "model_loaded": true}` when ready.

---

## Performance

| Metric | Target | Notes |
|--------|--------|-------|
| English response | < 3s | At `max_num_seqs=32` |
| Multilingual response | < 5s | Depends on translation overhead |
| GPU memory utilization | ≤ 80% | Hard cap for stability |

---

## HP ZGX Nano Value Proposition

This demo showcases **compliance by architecture** — the core differentiator of the HP ZGX Nano 
for regulated industries:

- **Data never leaves the device** — no cloud API calls, no data egress, no compliance overhead
- **Always on, zero marginal cost** — no GPU provisioning delays, no per-query billing
- **Open-source stack** — fully auditable by compliance and security teams
- **128GB unified memory** — fits models that require expensive multi-GPU cloud setups
```

---

## HP ZGX Nano Branding Checklist

Every demo must include these value props somewhere in the README and optionally in the frontend UI:

- [ ] "Data never leaves the device" — data sovereignty angle
- [ ] "No cloud dependencies" — compliance by architecture framing
- [ ] "HP ZGX Nano (NVIDIA GB10 Grace Blackwell)" — full product name at least once
- [ ] Specific performance numbers (response time, memory utilization)
- [ ] Target vertical called out explicitly (Federal, healthcare, academic, manufacturing)
- [ ] S.T.A.R. business value section in README

---

## Scaffold Quality Checklist

Before delivering the scaffold:

- [ ] All files present: `main.py`, `index.html`, `Dockerfile`, `.dockerignore`, `requirements.txt`, `README.md`
- [ ] `Dockerfile` uses `--platform=linux/arm64` and pinned Python version (not `:latest`)
- [ ] `GPU_MEMORY_UTILIZATION=0.80` set as ENV default in Dockerfile
- [ ] `MODEL_PATH` passed as runtime environment variable — not hardcoded
- [ ] Warmup call in `InferenceEngine.warmup()` implemented
- [ ] `/health` endpoint present and returns model load status
- [ ] README `docker run` command is complete and copy-paste runnable with all flags and env vars
- [ ] S.T.A.R. section in README filled in (not left as placeholder if context was provided)
- [ ] `configs/zgx-nano.yaml` included for vllm-tuner (copy from vllm-deployment skill template)
- [ ] Multi-service: only used if services are genuinely separate — not just to separate frontend
