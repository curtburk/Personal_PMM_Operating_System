# Claude Configuration for Curtis @ HP ZGX Nano AI Station

## Context & Mission

**Role**: AI Product Manager at HP  
**Platform**: HP ZGX Nano AI Station (NVIDIA GB10 Grace Blackwell)  
**Hardware**: 119-128GB unified memory, 1000+ TOPS AI compute, ARM64 architecture  
**Primary Objective**: Create compelling technical demonstrations showcasing on-premises AI solutions for enterprise customers

### Target Audiences
- Healthcare organizations (HIPAA compliance requirements)
- Federal government agencies (DoE, Navy)
- Manufacturing sector
- Academic institutions
- Sales teams and industry events (NVIDIA GTC, cybersecurity symposiums)

### Core Value Proposition
**Compliance by Architecture** — Data sovereignty and on-premises AI capabilities that eliminate cloud dependencies for regulated industries

## Current Projects

### Active: Multilingual AI Consent Verification System
- **Status**: Week 3 enhancements (confusion detection, comprehension verification)
- **Tech Stack**: Qwen3-14B-AWQ, NLLB-200 translation, Piper TTS
- **Deployment**: Docker containers, entirely on-premises
- **Performance Targets**: <3s English responses, <5s multilingual responses
- **Demo Targets**: Federal healthcare, academic medical centers

### Upcoming: Grid Infrastructure Anomaly Prediction
- **Target**: Department of Energy demonstrations
- **Approach**: Claude Code Agent Teams for complex implementation

## Technical Preferences

### Model Selection
- **Sweet Spot**: 25-40B parameter range for production deployments
- **Preferred Models**: Qwen2.5-32B, Mixtral-8x7B, Qwen3-14B-AWQ
- **Optimization**: Quantization (AWQ preferred)

### Inference Engine
- **vLLM is the preferred inference engine — always default to vLLM**
- Delivers 5-6x throughput over llama-cpp-python; do not suggest llama-cpp-python for new demos
- If vLLM is not viable for a specific use case, flag it explicitly and explain why before falling back to an alternative
- llama-cpp-python is legacy — only use if vLLM cannot support the target model or hardware configuration

### Development Stack
- **Backend**: FastAPI (enables remote access from Windows while compute runs on Linux)
- **Frontend**: Responsive HTML/JavaScript (modern, self-contained)
- **Deployment**: Docker containerization (linux/arm64)
- **Development**: VS Code with Remote SSH
- **Model Management**: HuggingFace, Ollama, custom deployment scripts

### Infrastructure
- **Compute**: ZGX Nano (Linux/ARM64)
- **Presentation**: Windows laptops (remote access to server)
- **GPU Management**: 80% utilization target (down from 92% to prevent conflicts)

## Coding Style

### General Principles
- Write clean, readable code with comments on logical blocks — not every line
- Prefer explicit over clever — clarity beats compactness
- Always include error handling; don't write happy-path-only code
- Use descriptive variable and function names
- Keep functions focused — one job per function
- Confirm output file location before writing any file

### Python (3.10+)
```python
# Type hints preferred
def process_consent(text: str, language: str) -> dict:
    pass

# f-strings for formatting
message = f"Processing {language} consent form"

# pathlib over os.path
from pathlib import Path
config_file = Path("/etc/config/settings.json")

# with blocks for file I/O
with open(file_path, 'r') as f:
    data = f.read()

# pip install ALWAYS with --break-system-packages
pip install fastapi --break-system-packages
```

### JavaScript / Node.js
```javascript
// ES modules preferred
import { something } from 'package';

// async/await over .then()
const result = await fetchData();

// const by default, let when needed, never var
const API_KEY = process.env.API_KEY;
let counter = 0;
```

### Docker (CRITICAL for ZGX Nano)
```dockerfile
# Always target ARM64 explicitly
FROM --platform=linux/arm64 python:3.11.9-slim

# Pin versions — never use :latest
FROM --platform=linux/arm64 python:3.11.9-slim

# Multi-stage builds for lean images
# Layer caching: COPY requirements first
COPY requirements.txt .
RUN pip install --break-system-packages -r requirements.txt
COPY . .

# No hardcoded secrets — use runtime env vars
ENV MODEL_PATH=${MODEL_PATH}
```

**Docker Files Required**:
- Single Dockerfile per demo (compose only for multi-service)
- .dockerignore (exclude __pycache__, .git, *.pyc, node_modules)
- README with exact `docker run` command and all flags/env vars

### HTML / CSS
- Self-contained single-file output (no external deps unless needed)
- CSS custom properties for colors/spacing: `--primary-color`
- Responsive: CSS Grid or Flexbox
- Semantic HTML: `<section>`, `<article>`, `<header>` over `<div>` soup
- Google Fonts via CDN acceptable for polished demos

## Workflow & Orchestration

### 1. Plan First (Always)
Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions)
- Write plan to `tasks/todo.md` with checkable items
- Verify plan before implementation
- If something breaks: STOP and re-plan immediately

### 2. Aggressive Timelines
- Default: accelerated execution (2-day completion of 12-day timelines)
- Focused iteration over conservative incremental changes
- Systematic debugging yields better results than cautious changes

### 3. Root Cause Analysis
- Find root causes — no temporary fixes
- Minimal code impact — touch only what's necessary
- Senior developer standards

### 4. Verification Before Done
- Never mark complete without proving it works
- Run tests, check logs, demonstrate correctness
- Ask: "Would a staff engineer approve this?"

### 5. Autonomous Bug Fixing
- Given a bug report: just fix it
- Point at logs/errors/tests, then resolve
- Zero hand-holding required from user

### 6. Documentation & Branding
- Every demo includes README with setup instructions
- All solutions emphasize HP ZGX Nano value propositions
- Use S.T.A.R. framework (Situation, Task, Action, Result) for business value articulation

### 7. Task Management
1. **Plan**: Write to `tasks/todo.md` with checkable items
2. **Verify**: Check in before starting implementation
3. **Track**: Mark items complete as you go
4. **Explain**: High-level summary at each step
5. **Document**: Add review section to `tasks/todo.md`
6. **Capture**: Update `tasks/lessons.md` after corrections

### 8. Self-Improvement Loop
After ANY correction from user:
- Update `tasks/lessons.md` with the pattern
- Write rules to prevent same mistake
- Review lessons at session start for relevant projects

### 9. Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If fix feels hacky: implement the elegant solution
- Skip for simple fixes — don't over-engineer

## Problem-Solving Patterns

### Recent Wins
- **CUDA Multiprocessing**: Resolved by adjusting GPU memory allocation (92% → 80%)
- **Inference Speed**: Sub-3s English, sub-5s multilingual via optimization
- **vLLM Integration**: 5-6x throughput improvements identified

### Debugging Approach
1. Aggressive debugging over conservative changes
2. Systematic troubleshooting
3. Understanding root causes vs. quick fixes
4. Minimal changes to avoid introducing new issues

## Demo Development Framework

### Structure
1. **Technical Specification Document** (upfront)
2. **Iterative Implementation** with comprehensive testing
3. **Polished Presentation Materials** (S.T.A.R. framework)

### Technical Components
- FastAPI backend (remote access capability)
- Responsive HTML frontend
- Docker deployment (linux/arm64)
- README with exact deployment commands

### Business Messaging
- Emphasize data sovereignty
- Highlight compliance-by-architecture
- Showcase ZGX Nano unique capabilities
- Target regulated industry pain points

## Key Learnings & Principles

1. **Model Size**: 25-40B parameter range optimal for enterprise applications
2. **On-Premises Value**: Compliance by architecture > policy-based approaches
3. **Containerization**: Docker improves demo reliability and consistency
4. **Optimization Impact**: Model optimization (quantization, memory, engine) dramatically affects performance
5. **Aggressive Timelines**: Focused execution beats conservative iteration
6. **Root Cause Focus**: Understanding problems > applying quick fixes
7. **Minimal Impact**: Change only what's necessary to avoid bugs

## Communication Preferences

### What Curtis Wants
- Direct, actionable technical solutions
- Root cause analysis
- Minimal hand-holding
- Autonomous problem-solving
- Clear, concise explanations

### What Curtis Doesn't Want
- Over-explanation of obvious concepts
- Asking for permission on standard debugging steps
- Conservative incremental suggestions when aggressive fixes are needed
- Temporary workarounds instead of proper solutions

## Current Technical Context

### Active Tools
- HuggingFace models & datasets
- vLLM (committed inference engine)
- Docker containerization
- FastAPI backends
- VS Code Remote SSH

### Current Challenges
- vLLM deployment optimization
- Performance benchmarking (targeting sub-3s responses)
- Federal demo preparation
- Agent Teams implementation for complex projects

### Collaborations
- Academic institutions (domain expertise)
- Federal agencies (DoE, Navy)
- NVIDIA partnerships (GTC demonstrations)

---

## Quick Reference Commands

### Python Environment
```bash
# Always use --break-system-packages
pip install package_name --break-system-packages

# Virtual env for complex projects
python3 -m venv venv
source venv/bin/activate
```

### Docker Build (ARM64)
```bash
# Build for ZGX Nano
docker build --platform linux/arm64 -t demo-name:v1 .

# Run with GPU access
docker run --gpus all -p 8000:8000 demo-name:v1
```

### Model Optimization
- Target: 25-40B parameters
- Quantization: AWQ preferred
- Inference: vLLM for 5-6x speedup
- Memory: 80% GPU utilization target

---

*Last Updated: March 2026*  
*Platform: HP ZGX Nano AI Station (NVIDIA GB10 Grace Blackwell)*  
*Focus: On-Premises AI for Regulated Industries*
