# 🎙️ Debrief.ai — Interview Rejection Analysis System

AI-powered interview coaching: upload audio → get instant feedback on clarity, depth, STAR method, filler words, and hiring probability.

---

## 📁 Project Structure

```
debrief-ai/
├── backend/          ← Node.js + Express API
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
├── ml-service/       ← Python FastAPI (transcription + AI analysis)
│   ├── main.py
│   └── requirements.txt
└── frontend/         ← React + Vite + Tailwind
    └── src/
        ├── pages/
        ├── components/
        └── hooks/
```

---

## ⚡ Quick Start (3 terminals)

### Prerequisites
- Node.js 18+
- Python 3.9+
- MongoDB (local or Atlas)
- Clerk account (free): https://dashboard.clerk.com

---

### 1️⃣ Backend Setup

```bash
cd backend
npm install
cp .env.example .env
# Edit .env — add MONGODB_URI and CLERK_SECRET_KEY
npm run dev
# Runs on http://localhost:5000
```

### 2️⃣ ML Service Setup

```bash
cd ml-service
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Optional: add OPENAI_API_KEY for real AI evaluation
uvicorn main:app --reload --port 8000
# Runs on http://localhost:8000
```

### 3️⃣ Frontend Setup

```bash
cd frontend
npm install
cp .env.example .env
# Edit .env — add VITE_CLERK_PUBLISHABLE_KEY
npm run dev
# Runs on http://localhost:5173
```

---

## 🔐 Clerk Setup (5 minutes)

1. Go to https://dashboard.clerk.com → Create application
2. Choose Email/Password + Google (optional)
3. Copy **Publishable Key** → paste in `frontend/.env` as `VITE_CLERK_PUBLISHABLE_KEY`
4. Copy **Secret Key** → paste in `backend/.env` as `CLERK_SECRET_KEY`

---

## 🧠 AI Modes

| Mode | Setup | Quality |
|------|-------|---------|
| **Mock (default)** | No keys needed | Smart deterministic analysis |
| **OpenAI GPT** | Add `OPENAI_API_KEY` to ml-service/.env | Real AI evaluation |
| **Whisper** | `pip install openai-whisper torch` | Real transcription |

The app works **fully out of the box** with mock mode — perfect for demos and hackathons.

---

## 🔄 Flow

```
User uploads audio
  → Frontend sends to /api/analyze (with Clerk JWT)
  → Backend verifies JWT, forwards audio to ML service
  → ML service transcribes + analyzes
  → Result stored in MongoDB
  → Dashboard renders cards
```

---

## 🌐 API Endpoints

### Backend (port 5000)
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | /api/analyze | ✅ | Upload audio for analysis |
| GET  | /api/history | ✅ | Get user's past analyses |
| GET  | /api/history/:id | ✅ | Get single analysis |

### ML Service (port 8000)
| Method | Path | Description |
|--------|------|-------------|
| POST | /analyze | Analyze audio file |
| GET  | /health  | Service health + capabilities |

---

## 📦 Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 18, Vite, Tailwind CSS, Recharts |
| Auth | Clerk |
| Backend | Node.js, Express, Mongoose |
| ML Service | Python, FastAPI, Whisper (optional) |
| Database | MongoDB |
| AI | OpenAI GPT-3.5 (optional, falls back to mock) |

---

## 🏆 Hackathon Tips

- Mock mode works without any paid API keys
- MongoDB Atlas free tier works perfectly
- Deploy backend to Railway, ML service to Render, frontend to Vercel
- For demo: record a ~60 second answer to "Tell me about a challenge you overcame"
