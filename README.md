# Interview AI

An AI-powered, full-stack interview preparation platform. Users upload their resume and a job description; the application uses **Google Gemini** to produce a structured interview report with tailored technical and behavioral questions, skill-gap analysis, a day-by-day prep plan, and a match score. Users can also generate a job-optimised resume PDF on demand.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Key Design Decisions](#key-design-decisions)

---

## Features

| Feature | Description |
|---|---|
| **AI Interview Report** | Gemini analyses the candidate's resume against the job description and returns a structured JSON report |
| **Match Score** | 0–100 score indicating how well the candidate fits the role |
| **Tailored Questions** | Technical and behavioral questions, each with interviewer intent and a suggested answer strategy |
| **Skill Gap Analysis** | Identifies missing or weak skills with severity ratings (low / medium / high) |
| **Prep Plan** | Day-by-day preparation schedule generated from the gap analysis |
| **AI Resume PDF** | Gemini rewrites the resume to better match the JD; Puppeteer renders it to a downloadable PDF |
| **Authentication** | JWT-based auth with HTTP-only cookies and a token blacklist for secure logout |
| **Report History** | Authenticated users can view all past interview reports from a personal dashboard |

---

## Tech Stack

### Backend
| Technology | Role |
|---|---|
| **Node.js + Express 5** | HTTP server and REST API |
| **TypeScript** | Type-safe server-side code |
| **MongoDB + Mongoose** | Persistent storage for users and interview reports |
| **Google Gemini (`@google/genai`)** | LLM for report generation and resume rewriting |
| **Zod + zod-to-json-schema** | Schema validation and structured JSON output from the AI |
| **Puppeteer** | Headless Chrome — renders AI-generated HTML resume to a downloadable PDF |
| **Multer** | In-memory PDF upload handling |
| **pdf-parse** | Extracts plain text from uploaded resume PDFs |
| **JWT + bcryptjs** | Stateless authentication with hashed passwords |

### Frontend
| Technology | Role |
|---|---|
| **React 19** | Component-based UI |
| **Vite** | Dev server and production bundler |
| **React Router 7** | Client-side routing with protected routes |
| **Tailwind CSS 4** | Utility-first styling |
| **Axios** | HTTP client with a shared instance for all API calls |

---

## Architecture

```
┌─────────────────────────────────────────────┐
│                   Browser                   │
│  React + Vite (localhost:5173)              │
│                                             │
│  AuthContext ──► login / register / logout  │
│  InterviewContext ──► reports, generation   │
└────────────────────┬────────────────────────┘
                     │  REST (JSON / multipart)
                     │  Cookies (HTTP-only JWT)
┌────────────────────▼────────────────────────┐
│          Express API  (localhost:3000)       │
│                                             │
│  /api/auth       ──► Auth Controller        │
│  /api/interview  ──► Interview Controller   │
│                       │                     │
│              ┌────────▼────────┐            │
│              │   AI Service    │            │
│              │  (Gemini API)   │            │
│              └────────┬────────┘            │
│                       │ structured JSON      │
│              ┌────────▼────────┐            │
│              │    MongoDB      │            │
│              │  Users / Reports│            │
│              └─────────────────┘            │
└─────────────────────────────────────────────┘
```

**Request flow for report generation:**
1. Frontend sends `multipart/form-data` (PDF resume + text fields) to `POST /api/interview/`
2. Multer stores the file in memory; pdf-parse extracts the text
3. AI Service composes a prompt and calls Gemini with a Zod-derived JSON schema to enforce structured output
4. The parsed report is persisted to MongoDB and returned to the client

---

## Project Structure

```
interview-ai/
├── Backend/
│   ├── server.ts                   # Entry point — DB connect, Express listen
│   ├── src/
│   │   ├── app.ts                  # Middleware setup, route mounting
│   │   ├── config/
│   │   │   └── database.ts         # Mongoose connection
│   │   ├── controllers/
│   │   │   ├── auth.controller.ts
│   │   │   └── interview.controller.ts
│   │   ├── middlewares/
│   │   │   ├── auth.middleware.ts  # JWT verification + blacklist check
│   │   │   └── file.middleware.ts  # Multer config
│   │   ├── models/
│   │   │   ├── user.model.ts
│   │   │   ├── blacklist.model.ts
│   │   │   └── interviewReport.model.ts
│   │   ├── routes/
│   │   │   ├── auth.routes.ts
│   │   │   └── interview.routes.ts
│   │   ├── services/
│   │   │   └── ai.service.ts       # Gemini calls for report + resume PDF
│   │   └── types/
│   │       └── *.ts                # Shared TypeScript interfaces
│   ├── .env.example                # Required env var template
│   └── package.json
│
├── Frontend/
│   ├── src/
│   │   ├── App.jsx                 # Root — providers + router
│   │   ├── app.routes.jsx          # Route definitions
│   │   ├── features/
│   │   │   ├── auth/               # Login, Register, AuthContext, useAuth
│   │   │   └── interview/          # Home dashboard, Interview detail, InterviewContext
│   │   └── components/
│   │       └── Button.jsx
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB instance (local or Atlas)
- Google Gemini API key

### Backend

```bash
cd Backend
npm install
cp .env.example .env   # fill in the values (see below)
npm run dev            # starts on http://localhost:3000
```

### Frontend

```bash
cd Frontend
npm install
npm run dev            # starts on http://localhost:5173
```

---

## Environment Variables

Create `Backend/.env` based on `Backend/.env.example`:

```env
MONGO_URI=            # MongoDB connection string
JWT_SECRET=           # Secret key for signing JWTs
GOOGLE_GENAI_API_KEY= # Google Gemini API key
```

---

## API Reference

### Auth — `/api/auth`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/register` | Public | Register with `username`, `email`, `password` |
| `POST` | `/login` | Public | Login; sets HTTP-only JWT cookie |
| `GET` | `/logout` | Public | Clears cookie, blacklists current token |
| `GET` | `/get-me` | Private | Returns the authenticated user's profile |

### Interview — `/api/interview`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/` | Private | `multipart/form-data` — `resumePdf`, `selfDescription`, `jobDescription` → generates and saves AI report |
| `GET` | `/` | Private | Returns summary list of all reports for the authenticated user |
| `GET` | `/report/:interviewId` | Private | Returns the full report by ID |
| `POST` | `/resume/pdf/:interviewReportId` | Private | Generates a tailored resume from an existing report → streams a PDF |

---

## Key Design Decisions

**Structured AI output via Zod schemas**
Rather than parsing free-form LLM text, the AI service converts a Zod schema to a JSON Schema and passes it to Gemini's `responseMimeType: "application/json"` + `responseSchema` fields. This guarantees the response matches the expected shape before it ever touches the database.

**Token blacklist for logout**
JWTs are stateless by design, so logout is implemented by storing the token in a MongoDB `Blacklist` collection with a TTL matching the token's expiry. The auth middleware checks this collection on every protected request.

**In-memory PDF processing**
Multer is configured with `memoryStorage()` so the uploaded resume never touches disk. pdf-parse operates directly on the `Buffer`, which keeps the server stateless and avoids file-system cleanup concerns.

**Puppeteer for PDF generation**
The AI generates an HTML string for the tailored resume. Puppeteer launches a headless Chromium instance, loads the HTML, and calls `page.pdf()` — producing a print-quality PDF without any external PDF library dependencies.
