<div align="center">

# GuardMAS

**Deterministic Runtime Defense for Multi-Agent LLM Systems**

*Preventing Indirect Prompt Injection, Cross-Agent Permission Laundering, and HITL Approval Fatigue*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![Next.js 15](https://img.shields.io/badge/Workbench-Next.js_15-000000?style=flat-square&logo=next.js&logoColor=white)](package.json)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25393658-0f766e?style=flat-square)](https://doi.org/10.5281/zenodo.25393658)
[![Paper](https://img.shields.io/badge/Paper-PDF-dc2626?style=flat-square&logo=adobeacrobatreader&logoColor=white)](GuardMAS_Paper_Final.pdf)

</div>

---

## Overview

**GuardMAS** is the official replication package and interactive workbench for *“GuardMAS: A Runtime Capability-Attenuated Taint Tracking Framework to Prevent Cascading Prompt Injection in Multi-Agent Systems”*.

Instead of relying on probabilistic prompt filters inside an LLM's context window, GuardMAS enforces security invariants **deterministically outside the model** across four coordinated runtime layers.

---

## Architecture

```text
Tool Outputs / Untrusted Inputs / Inter-Agent Messages
                        │
                        ▼
  1. Dynamic Cross-Agent Taint Tracking      (src/taint/)
     Conservative provenance tagging resilient to semantic laundering
                        │
                        ▼
  2. Monotonic Capability Attenuation        (src/capabilities/)
     Cryptographic tokens intersected on delegation or taint exposure
                        │
                        ▼
  3. Deterministic Action Interception       (src/interceptor/guard.py)
     Pre-execution sink validation enforcing Non-Amplification
                        │
                        ▼
  4. Risk-Stratified Action Staging          (src/interceptor/staging.py)
     Deduplication, batching & prioritization to reduce HITL fatigue
                        │
                        ▼
         Allow  /  Stage for Review  /  Deny
```

---

## Key Highlights

- **Four-Layer Runtime Reference Implementation (`src/`)**: Clean, modular Python implementation covering base/live/mock agents, taint propagation, capability attenuation, interception, action staging, and a unified OpenRouter multi-model LLM interface.
- **Reproducible Evaluation Suite (`benchmarks/` & `scripts/`)**:
  - Official **AgentDojo** evaluation pipeline and live un-stubbed runs (`run_official_agentdojo_benchmark.py`, `run_live_api_agentdojo.py`, `scripts/run_live_api_agentdojo_v2.py`, `scripts/run_live_api_agentdojo_v3.py`).
  - Component-wise **ablation study** (`run_ablation.py`, `scripts/run_full_ablation.ts`).
  - **Multi-model live LLM evaluation** via OpenRouter (`run_multi_model_benchmark.py`).
  - **Monte Carlo HITL inspection/fatigue study** (`run_hitl_inspection_study.py`).
  - Table reproduction script (`run_reproduce_all_tables.py`) and saved summary/trace artifacts.
- **Interactive Next.js 15 Workbench (`app/`, `components/`, `lib/`)**: Web UI (`GuardMASWorkbench.tsx` and `PaperPreview.tsx`) with API routes for benchmarks, mediation, paper preview, tests, and health checks.
- **Complete Manuscript & Replication Artifacts**: Full LaTeX sources (`paper/`, `paper_tdsc/`), compiled PDF (`GuardMAS_Paper_Final.pdf`), threat model and submission docs (`docs/`), and Overleaf/arXiv/replication archives.
- **Automated Unit Verification (`tests/`)**: Dedicated tests for the autonomous PDP, core GuardMAS invariants, and staging/fatigue mitigation.

---

## Repository Structure

```text
Essay-/
├── src/                        # Core Python defense framework
│   ├── agents/                 # Base, live LLM, and mock agent implementations
│   ├── capabilities/           # Capability tokens & monotonic attenuation
│   ├── interceptor/            # Deterministic runtime guard & HITL staging buffer
│   ├── llm/                    # Unified LLM client (OpenRouter multi-model support)
│   └── taint/                  # Provenance tags & cross-agent taint tracker
├── benchmarks/                 # AgentDojo, ablation, multi-model, HITL & table scripts
├── scripts/                    # Live API v2/v3 AgentDojo runners & full ablation traces
├── tests/                      # Unit tests (guardmas, autonomous PDP, staging & fatigue)
├── app/                        # Next.js 15 interactive workbench & API routes
│   └── api/                    # benchmarks, health, mediate, paper, tests
├── components/                 # GuardMASWorkbench & PaperPreview UI components
├── lib/guardmas/               # TypeScript GuardMAS runtime utilities
├── paper/                      # Primary LaTeX manuscript, figures & Overleaf/arXiv zips
├── paper_tdsc/                 # IEEE TDSC manuscript, supplementary LaTeX & Overleaf zip
├── docs/                       # THREAT_MODEL.md, ROADMAP.md, submission kit & ablation JSON
├── CITATION.cff                # Machine-readable citation metadata
├── GuardMAS_Paper_Final.pdf    # Compiled manuscript PDF
└── LICENSE                     # MIT License
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Runtime Framework & Benchmarks** | Python 3.10+, OpenRouter API, AgentDojo evaluation pipelines |
| **Interactive Workbench** | Next.js 15.2, React 19, TypeScript 5.7, Tailwind CSS v4, Motion |
| **Paper & Artifacts** | LaTeX (`main.tex`, `supplementary.tex`, `references.bib`), Zenodo archive |

---

## Quick Start & Reproduction

### 1. Python Framework & Benchmarks

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux / macOS:
source venv/bin/activate

# Install Python dependencies if using a requirements file in your environment,
# and optionally configure OpenRouter keys for live LLM runs:
cp .env.example .env
```

```bash
# Run unit tests
python -m unittest discover tests

# Primary AgentDojo benchmark
python benchmarks/run_official_agentdojo_benchmark.py

# Component-wise ablation study
python benchmarks/run_ablation.py

# Monte Carlo HITL fatigue modeling
python benchmarks/run_hitl_inspection_study.py

# Live multi-model LLM evaluation (requires OPENROUTER_API_KEY)
python benchmarks/run_multi_model_benchmark.py
```

### 2. Interactive Next.js Workbench

```bash
npm install
cp .env.example .env.local   # Optional: set OPENROUTER_API_KEY for live simulation
npm run dev                  # http://localhost:3000
```

Production build:

```bash
npm run build
npm run start
```

---

## Citation

If you use GuardMAS or its benchmark traces in your research, please cite:

```bibtex
@software{ostovari_guardmas,
  author    = {Ostovari, Rasool},
  title     = {GuardMAS: A Runtime Capability-Attenuated Taint Tracking Framework to Prevent Cascading Prompt Injection in Multi-Agent Systems},
  doi       = {10.5281/zenodo.25393658},
  url       = {https://doi.org/10.5281/zenodo.25393658},
  license   = {MIT}
}
```

See [CITATION.cff](CITATION.cff) and [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md) for additional metadata and security assumptions.

---

## License

Released under the [MIT License](LICENSE).
