### 1. Yêu cầu

- **Python 3.9+**
- **Node.js 18+**
- **pnpm** (preferred) hoặc npm/yarn

### 2. Backend Setup

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

backend chạy trên `http://localhost:8000`.

### 3. Frontend Setup

```bash
cd scheduler
pnpm install
pnpm dev
```

frontend chạy trên `http://localhost:3000`.
