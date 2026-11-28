# 🌿 Plant Doctor — AI Tomato Disease & Pest Detection

> **Scope:** Tomato leaves only (11 classes: 10 diseases/pests + healthy).  
> **Honest accuracy:** 80.5% test accuracy, macro F1 0.80.  
> Weakest classes: *powdery_mildew* (F1 0.58), *Late_blight* (F1 0.65).  
> This is why **"Ask an Expert"** exists — AI is guidance, not a substitute for a qualified agronomist.

---

## Architecture

```
D:/plant-doctor/
├── backend/          FastAPI · SQLAlchemy · SQLite · JWT · slowapi
│   ├── app/
│   │   ├── api/      auth, scans, explanation, consultations, feedback, admin, experts
│   │   ├── models/   SQLAlchemy ORM (User, ExpertProfile, Scan, Consultation, Feedback, AuditLog)
│   │   ├── schemas/  Pydantic request/response schemas
│   │   ├── services/ model_loader, groq_client, knowledge_base, pdf_generator
│   │   └── core/     config (pydantic-settings), database, security (JWT + bcrypt)
│   ├── scripts/      seed_admin.py, seed_demo.py, e2e_test.py
│   └── tests/        pytest: roles, predict, preprocessing, feedback, groq fallback
├── frontend/         React 18 · Vite · TypeScript · Tailwind CSS v3 · shadcn-style
│   └── src/
│       ├── pages/    LandingPage, LoginPage, RegisterPage
│       │             user/: Dashboard, Scan, Result, History, Consultations, Profile
│       │             expert/: Dashboard, Queue, Consultation, Profile
│       │             admin/: Dashboard, Users, Experts, Scans, Settings
│       ├── components/layout/, ui/
│       ├── context/  AuthContext (JWT, role-based redirect)
│       └── services/ auth.ts, scan.ts, admin.ts
├── model/            tomato_cnn_best_val.keras · class_names.json
├── docker/           nginx.conf
├── Dockerfile.backend
├── Dockerfile.frontend
├── docker-compose.yml
└── PROGRESS.md
```

---

## Quick Start (Local Development)

### Prerequisites

- Python 3.11+ (TensorFlow 2.21+ required)
- Node.js 20+
- The trained model file at `model/tomato_cnn_best_val.keras`

### 1. Backend

```bash
cd D:/plant-doctor/backend

# Install dependencies
pip install -r requirements.txt
pip install bcrypt==4.2.1 fpdf2 email-validator pydantic-settings

# Create environment file
cp .env.example .env
# Edit .env — set GROQ_API_KEY, ADMIN_EMAIL, ADMIN_PASSWORD

# Seed the database (creates admin + demo expert + demo farmer)
python scripts/seed_admin.py

# Start the server
python -m uvicorn main:app --reload --port 8000
# → http://localhost:8000
# → http://localhost:8000/docs  (Swagger UI)
```

### 2. Frontend

```bash
cd D:/plant-doctor/frontend

npm install
npm run dev
# → http://localhost:5173
```

---

## Environment Variables

Copy `backend/.env.example` to `backend/.env` and fill in:

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `SECRET_KEY` | ✅ | — | JWT signing key (generate: `python -c "import secrets; print(secrets.token_hex(32))"`) |
| `ADMIN_EMAIL` | ✅ | — | First admin account email |
| `ADMIN_PASSWORD` | ✅ | — | First admin password (min 8 chars, 1 upper, 1 lower, 1 digit) |
| `GROQ_API_KEY` | ⚠️ | `""` | Groq API key. If blank, explanations use local knowledge base (fallback mode) |
| `GROQ_MODEL` | — | `llama-3.3-70b-versatile` | Groq model name |
| `GROQ_BASE_URL` | — | `https://api.groq.com/openai/v1` | Groq API base URL |
| `DATABASE_URL` | — | `sqlite:///./plant_doctor.db` | SQLAlchemy database URL |
| `CORS_ORIGINS` | — | `["http://localhost:5173"]` | Allowed frontend origins |
| `CONFIDENCE_THRESHOLD` | — | `0.60` | Below this, show "Uncertain" warning (admin-configurable) |
| `MAX_UPLOAD_MB` | — | `8` | Max image upload size in MB |

> ⚠️ **Never commit `.env`** — it is in `.gitignore`. Never call Groq from the frontend.

---

## Demo Accounts

After running `python scripts/seed_admin.py`:

| Role | Email | Password |
|------|-------|----------|
| **Admin** | `admin@plantdoctor.agriculture` | *(from `ADMIN_PASSWORD` in `.env`)* |
| **Expert** | `expert@plantdoctor.agriculture` | `ExpertPlantDoctor2026!` |
| **Farmer** | `farmer@plantdoctor.agriculture` | `FarmerPlantDoctor2026!` |

---

## Role Walkthrough

### 👩‍🌾 Farmer Portal (`/login` → Farmer)

1. **Register** at `/register` or use demo farmer account
2. **Upload** a tomato leaf photo on the **Scan** page (drag-drop, camera, or file picker; 8 MB limit, JPEG/PNG/WebP)
3. **Results** page shows:
   - Top-3 predictions with confidence bars
   - Grad-CAM heatmap overlay (toggle on/off)
   - Tabbed explanation (Summary · Remedies · Prevention) from Groq or local fallback
   - **"Offline Advice" badge** when Groq is unavailable
   - **Feedback buttons**: "Was the AI correct? Yes/No", "Was explanation helpful? Yes/No"
   - **"Ask an Expert"** button → creates consultation request
   - **"Ask Plant Doctor"** follow-up chat
   - **PDF download** for the full report
4. **History** page lists past scans with thumbnails
5. **Consultations** page shows expert replies with verified badge

### 🔬 Expert Portal (`/login` → Expert)

1. **Register** with public credentials (degrees, institution, specialisation, years of experience, bio)
2. Account is **pending** until an admin approves it
3. **Consultation queue** sorted by low-confidence scans first
4. Each consultation shows: leaf image, Grad-CAM overlay, AI top-3, AI explanation, farmer's note
5. **Reply form**: mark AI as Correct/Incorrect, pick actual disease, write advice
6. Farmer sees expert's public profile (verified badge) next to the reply

### 👑 Admin Portal (`/login` → Admin)

1. **Dashboard** — KPI tiles (users, experts, scans, consultations), disease distribution chart, daily scan trend, satisfaction rate
2. **Expert Management** — approve / reject / suspend expert accounts
3. **User Management** — view all users, suspend/activate
4. **Scan Audit** — all scans with thumbnails, confidence, disease name
5. **AI Monitoring** — per-class counts, confidence histogram, accuracy estimate from expert labels, flagged low-confidence scans, CSV export for retraining
6. **Groq Monitoring** — requests, failures, latency, fallback rate, per-language usage
7. **Settings** — confidence threshold slider, max upload MB, Groq model, supported languages

---

## API Reference

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/health` | Public | Health check |
| GET | `/api/classes` | Public | 11 disease class names |
| POST | `/api/auth/register` | Public | Register user/expert |
| POST | `/api/auth/login` | Public | Get JWT token |
| GET | `/api/auth/me` | Any | Get current user |
| POST | `/api/predict` | Optional | Predict disease from image |
| GET | `/api/scans/` | Farmer | Scan history |
| GET | `/api/scans/{id}` | Farmer | Single scan details |
| GET | `/api/scans/{id}/pdf` | Farmer | Download PDF report |
| POST | `/api/explanation/` | Optional | Get AI explanation |
| POST | `/api/consultations/` | Farmer | Request expert consultation |
| GET | `/api/consultations/queue` | Expert | Expert consultation queue |
| PUT | `/api/consultations/{id}/reply` | Expert | Submit expert reply |
| POST | `/api/feedback/` | Farmer | Submit feedback |
| GET | `/api/admin/stats` | Admin | KPI statistics |
| GET | `/api/admin/users` | Admin | List users |
| GET | `/api/admin/experts` | Admin | List experts |
| PUT | `/api/admin/experts/{id}/status` | Admin | Approve/reject/suspend expert |
| GET | `/api/admin/settings` | Admin | Get system settings |
| PUT | `/api/admin/settings` | Admin | Update system settings |

Full interactive docs: **http://localhost:8000/docs**

---

## Model Details

| Attribute | Value |
|-----------|-------|
| Framework | TensorFlow/Keras 2.21+ |
| Input | 224 × 224 RGB, float32, **raw 0–255** (do NOT divide by 255) |
| Architecture | CNN with internal scaling layer |
| Classes | 11 (10 diseases + healthy) |
| Test accuracy | **80.5%** |
| Macro F1 | **0.80** |
| Weakest class | *powdery_mildew* F1=0.58, *Late_blight* F1=0.65 |

**Class names** (exact, as in `class_names.json`):

| # | Class | Notes |
|---|-------|-------|
| 0 | `Bacterial_spot` | |
| 1 | `Early_blight` | |
| 2 | `Late_blight` | Weaker (F1 0.65) |
| 3 | `Leaf_Mold` | |
| 4 | `Septoria_leaf_spot` | |
| 5 | `Spider_mites Two-spotted_spider_mite` | Pest, not disease |
| 6 | `Target_Spot` | |
| 7 | `Tomato_Yellow_Leaf_Curl_Virus` | |
| 8 | `Tomato_mosaic_virus` | |
| 9 | `healthy` | |
| 10 | `powdery_mildew` | Weakest (F1 0.58) |

---

## Groq Explanation Schema

Explanations are validated with Pydantic before serving. Required fields:

```json
{
  "summary": "...",
  "causes": "...",
  "symptoms": "...",
  "immediate_steps": "...",
  "organic_remedy": "...",
  "chemical_remedy": "...",
  "chemical_safety": "...",
  "prevention": "...",
  "recovery_time": "...",
  "when_to_consult_expert": "..."
}
```

If Groq fails or no API key is set → **fallback** to local `knowledge_base.py` (all 11 classes, English only with "Offline Advice" badge).

---

## Running Tests

```bash
cd D:/plant-doctor/backend
python -m pytest tests/ -v

# Specific test files:
python -m pytest tests/test_roles.py -v           # Role enforcement
python -m pytest tests/test_predict.py -v         # Predict endpoint
python -m pytest tests/test_preprocessing.py -v  # Preprocessing correctness
python -m pytest tests/test_feedback.py -v        # Feedback uniqueness
python -m pytest tests/test_groq_fallback.py -v  # Groq fallback

# Full E2E integration test (requires running server):
python scripts/e2e_test.py
```

---

## Docker (Production)

```bash
# Copy and fill in environment variables
cp backend/.env.example backend/.env
# Edit backend/.env

# Build and start everything
docker compose up --build

# Backend: http://localhost:8000
# Frontend (nginx): http://localhost:80
```

> The model file (`model/tomato_cnn_best_val.keras`) must exist before building.  
> TensorFlow model load takes ~30–60 seconds on first startup — the healthcheck accounts for this.

---

## Security Notes

- All routes enforce roles **server-side**. Frontend guards are UX only.
- Passwords are hashed with bcrypt (never stored or returned in plaintext).
- Uploaded files get random UUIDs as filenames; only JPEG/PNG/WebP accepted.
- LLM output is validated against a strict Pydantic schema before serving.
- API keys are read only from server-side `.env` — never from the frontend.
- Rate limiting: 5/min on login, 30/min on predict, 20/min on Groq calls.
- CORS restricted to configured frontend origin.

---

## Honest Limitations

- **Tomato leaves only.** Other crops produce unreliable results.
- **80.5% accuracy.** 1 in 5 predictions may be wrong.
- **Low-confidence warning** (< 60%) is shown in the UI — always heed it.
- **Powdery mildew and Late blight** are the weakest classes.
- **AI advice is guidance, not a substitute for a qualified agronomist.**
- **Photo quality matters.** Good lighting, single leaf centred, no blur.

---

## Supported Languages (AI Explanations)

English · Hindi · Kannada · Telugu · Tamil · Marathi · Bengali

Language is set in the user profile and can be changed per-scan. Fallback knowledge base is English only.

---

*Plant Doctor is an independent project. It is not affiliated with or endorsed by any government agricultural body or research institution.*
