# Observability, Monitoring & QA: Optimisation-de-plannings-avec-DQN

`Optimisation-de-plannings-avec-DQN` incorporates a standardized 4-Pillar Observability and Quality Assurance Suite.

---

## 📊 1. Prometheus Metrics & Grafana Dashboards
- **Prometheus Config**: `monitoring/prometheus/prometheus.yml`
- **Grafana Dashboard**: `monitoring/grafana/dashboard.json`
- **Metrics Exposed**:
  - `http_requests_total`
  - `http_request_duration_seconds`
  - `eval_metric_accuracy`
  - `eval_metric_quality_index`

---

## 🏥 2. Health Endpoints
- **Liveness Probe**: `monitoring/health.py` (`check_liveness()`) / `monitoring/health.js`
- **Readiness Probe**: `monitoring/health.py` (`check_readiness()`) / `monitoring/health.js`
- **Status API**: `monitoring/health.py` (`get_health_status()`) returning JSON status `UP`.

---

## 🧪 3. Synthetic Evaluation Harness
- **Harness Entrypoint**: `scripts/eval_harness.py` / `scripts/eval_harness.js`
- Computes synthetic latency, accuracy, and overall quality index score (e.g. `0.95`).

---

## 🛡️ 4. Automated Testing & CI/CD
- **Test Suite**: `tests/test_monitoring_and_qa.py`
- **GitHub Actions Workflow**: `.github/workflows/ci_qa_monitoring.yml`
- Runs on every push to `main` and verifies 100% green status.
