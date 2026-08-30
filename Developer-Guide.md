# Developer Guide: Optimisation-de-plannings-avec-DQN

## 🌿 Branching Policy & Standard
- **Primary Branch**: `main` (No `master` branch allowed).
- All changes must pass the automated `.github/workflows/ci_qa_monitoring.yml` pipeline before merging.

---

## 🔄 CI/CD Pipeline Flow
1. **Checkout**: GitHub Actions checks out code.
2. **Environment Setup**: Python 3.10 / Node 18 setup with `PYTHONPATH: .`.
3. **QA Pytest**: Runs `pytest tests/test_monitoring_and_qa.py`.
4. **Evaluation Harness**: Executes `python scripts/eval_harness.py`.
5. **Observability Verification**: Validates Prometheus and Grafana spec files.
