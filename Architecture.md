# Architecture

Modular monolith with cleanly separated modules.

| Component | Technology |
|---|---|
| Web Server | FastAPI + Uvicorn |
| Physics | Pure Python (NumPy), optional PyTorch GPU |
| Training | TRL + Unsloth + GRPO |
| Integrations | DWSIM, Cantera, ChemSep, OPC-UA, Azure DT |
| Deployment | Docker, K8s, HF Space |
| Testing | 86 tests, 92% coverage |
