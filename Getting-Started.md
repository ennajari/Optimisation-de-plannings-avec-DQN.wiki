# Getting Started with Optimisation-de-plannings-avec-DQN

## 📋 Prerequisites
- **Node.js** (v18+) or **Python** (v3.10+)
- **Git** & **GitHub CLI** (`gh`)
- **Docker** (optional for containerized deployments)

---

## ⚙️ Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Bosaj/Optimisation-de-plannings-avec-DQN.git
   cd Optimisation-de-plannings-avec-DQN
   ```

2. **Environment Configuration**:
   Copy `.env.example` to `.env` if available:
   ```bash
   cp .env.example .env
   ```

3. **Install Dependencies**:
   ```bash
   # Python dependencies
   pip install -r requirements.txt
   
   # Node.js dependencies (if applicable)
   npm install
   ```

4. **Run Evaluation & Tests**:
   ```bash
   python scripts/eval_harness.py
   python -m pytest tests/test_monitoring_and_qa.py
   ```
