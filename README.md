# VOYAGR

An AI-powered travel planning application that helps turn travel ideas into structured itineraries and useful place recommendations. VOYAGR combines conversational trip planning, location-based discovery, personalized suggestions, and a manual itinerary workflow in one web application.

<p align="center">
  <a href="https://voyagrf16.vercel.app">Live application</a>
  ·
  <a href="https://github.com/AadityaPala/voyagr">Source code</a>
</p>

## Highlights

- **AI trip planning** — describe a destination, duration, interests, and constraints in natural language to generate a structured, day-by-day itinerary.
- **Travel and lifestyle discovery** — ask for recommendations for attractions, food, and other travel-related interests.
- **Location-based suggestions** — request nearby or related places while excluding destinations already selected.
- **Personalized recommendations** — use recent search history and places added to a trip to generate suggestions tailored to the user's interests.
- **Manual itinerary builder** — create and save a trip with selected places and notes.
- **Accounts and authentication** — sign up, log in, retrieve a user profile, and protect user-specific endpoints with JWT bearer tokens.
- **Email OTP workflow** — send and verify one-time passcodes using SendGrid.
- **PDF export** — generate a shareable PDF from the itinerary interface.
- **Responsive interface** — a React application with theme controls and reusable UI components.

## How it fits together

```text
┌────────────────────────────┐
│     React + TypeScript     │
│       Vite frontend        │
└──────────────┬─────────────┘
               │ HTTP / JSON
               ▼
┌────────────────────────────┐
│        FastAPI API         │
│ Auth · Travel · Planner    │
│ Recommendations            │
└───────┬──────────┬─────────┘
        │          │
        ▼          ▼
┌──────────────┐  ┌────────────────────┐
│   MongoDB    │  │ Groq-hosted LLM    │
│ Users, trips │  │ via LangChain      │
│ and history  │  │ itinerary & place  │
└──────────────┘  │ recommendations   │
                  └────────────────────┘
        │
        ▼
┌────────────────────────────┐
│ SendGrid email delivery    │
│ OTP messages               │
└────────────────────────────┘
```

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, React Router, Tailwind CSS |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| AI integration | LangChain, LangChain-Groq, Groq (Llama 3.3 70B Versatile) |
| Database | MongoDB, Motor, PyMongo |
| Authentication | JWT, python-jose, password hashing |
| Email | SendGrid |
| PDF generation | jsPDF, html2canvas |

## Repository layout

```text
voyagr/
├── backend/
│   ├── main.py                 # FastAPI app and router registration
│   ├── auth.py                 # Password, token and OTP helpers
│   ├── config.py               # Environment-based configuration
│   ├── database.py             # MongoDB connection and collections
│   ├── models.py               # User, trip and request models
│   ├── schemas.py              # API schemas
│   ├── router/
│   │   ├── auth_routes.py      # Signup, login, profile and OTP routes
│   │   ├── tripai.py           # Conversational travel AI
│   │   ├── recommendations.py  # Personalized recommendations
│   │   └── manual.py           # Manual planner and location suggestions
│   └── requirements.txt
└── frontend/
    ├── src/                    # Pages, forms, cards and shared components
    ├── public/                 # Static assets
    ├── package.json
    └── vercel.json
```

## Getting started

### Prerequisites

- Python 3.10+ (Python 3.11 is recommended)
- Node.js and npm
- A MongoDB database
- A Groq API key
- SendGrid credentials for email OTP delivery

### 1. Configure the backend

From the repository root:

```bash
cd backend
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -r requirements.txt
```

Create `backend/.env`:

```dotenv
# MongoDB
MONGODB_URL=mongodb://localhost:27017
DATABASE_NAME=voyagr

# JWT
SECRET_KEY=replace_with_a_long_random_secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

# Groq
GROQ_API_KEY=your_groq_api_key

# SendGrid (required for email OTP delivery)
SENDGRID_API_KEY=your_sendgrid_api_key
SENDGRID_SENDER_EMAIL=verified-sender@example.com
SENDGRID_SENDER_NAME=Voyagr
```

Use a strong, unique `SECRET_KEY` in every deployed environment. Do not commit `.env` files or API credentials.

Start the backend:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`. FastAPI's interactive documentation is available at `http://localhost:8000/docs`.

### 2. Configure the frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Create `frontend/.env.local`:

```dotenv
VITE_BACKEND_URL=http://localhost:8000
```

Start the Vite development server:

```bash
npm run dev
```

Vite prints the local development URL in the terminal (normally `http://localhost:5173`).

### 3. Build for production

From `frontend/`:

```bash
npm run build
npm run preview
```

The production build is generated in `frontend/dist`.

## API overview

The backend is organized into FastAPI routers:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/auth/signup` | Register a user |
| `POST` | `/auth/token` | Authenticate and issue a JWT |
| `GET` | `/auth/me` | Retrieve the authenticated user's profile |
| `POST` | `/auth/send-otp` | Send an email OTP |
| `POST` | `/auth/verify-otp` | Verify an email OTP |
| `DELETE` | `/auth/delete-account` | Delete the authenticated user's account |
| `GET` | `/travel/generate` | Generate a travel, food, or lifestyle AI response |
| `POST` | `/manual/create` | Save a manually assembled trip |
| `POST` | `/manual/location-recommendations` | Get location-based place recommendations |
| `POST` | `/recommendations/personalized` | Generate suggestions from search history and selected places |

Most user-specific endpoints require an `Authorization: Bearer <token>` header. Refer to `/docs` for request schemas and response examples.

## Development notes

- The backend uses Groq through LangChain to produce structured JSON responses consumed by the frontend.
- Search history is stored with the user record in MongoDB and is used by the personalized recommendation flow.
- CORS is currently configured for the local Vite origin and the deployed VOYAGR frontend. Add any other frontend origin to the allowlist in `backend/main.py`.
- AI-generated place information can change or be incomplete. Verify details such as opening hours, entry fees, and travel arrangements before relying on them.

## License

No license file is currently included in this repository. Contact the repository owner before redistributing or reusing the project.
