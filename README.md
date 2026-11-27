# SIH-26128 | AI-Enabled Livestock Health Platform

**Livestock health surveillance • Full-stack development • AI-assisted behavioural screening**

A prototype combining a livestock health management web application with a computer vision scanner. The project explores how digital reporting, role-based workflows and video analysis can support farmers, veterinary officers and government officials.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Status](https://img.shields.io/badge/Status-Prototype-blue)

## Project overview

The repository brings together two components:

| Component | Purpose |
| --- | --- |
| [Livestock Health Platform](./livestock-health-platform) | Role-based web portals, livestock records, health and mortality reporting, case workflows and API services. |
| [Livestock AI Health Scanner](./livestock-ai-health-scanner) | Uploaded-video cow detection, individual tracking and conservative behavioural screening. |

## Features represented in the codebase

- Separate farmer, veterinary officer and government portal routes.
- Animal registration, herd management, health and mortality reports, vaccination and treatment workflows.
- Username/password login, JWT bearer authentication and role-based route guards.
- Demo authentication and offline-first workflow components for prototype demonstrations.
- Cow detection and tracking with YOLO, per-animal movement summaries and behavioural screening.
- English, Telugu and Hindi localization resources.

## Architecture

```mermaid
flowchart TD
    U["Farmers / Vets / Government"] --> UI["React + TypeScript web client"]
    UI --> AUTH["Auth context and route guards"]
    AUTH --> API["FastAPI REST API"]
    API --> SEC["JWT validation and role dependencies"]
    API --> DB["Database repository"]
    DB --> SQ["SQLite local backend"]
    DB -.-> PG["Supabase / PostgreSQL schema and integration"]
    V["Uploaded livestock video"] --> CV["Streamlit scanner / YOLO tracking"]
    CV --> R["Per-animal behavioural report"]
```

The scanner is presented separately here; the diagram does not imply that all scanner outputs are integrated into the web application.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS, React Router |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| Data | SQLite, Supabase/PostgreSQL schema and integration components |
| Computer vision | YOLO / Ultralytics, Streamlit |
| Testing | pytest, httpx |

## Authentication and security

The current backend accepts form-encoded credentials at `POST /api/v1/auth/login`, checks the user record and issues a signed HS256 JWT. FastAPI dependencies validate bearer tokens and support role enforcement. The frontend maintains a session and uses protected routes and role guards to control navigation.

- [Backend authentication endpoint](./livestock-health-platform/backend/app/api/v1/endpoints/auth.py)
- [Password and JWT helpers](./livestock-health-platform/backend/app/core/security.py)
- [Frontend authentication service](./livestock-health-platform/frontend/src/auth/AuthService.ts)
- [User profile schema and RLS policies](./livestock-health-platform/backend/app/db/migrations/002_phase0_5_user_profiles.sql)

**Development / demonstration only:** the current code includes demo authentication, browser-local mock registration, a development password verification fallback and browser-local session storage. These are not production-grade security controls. The Supabase profile schema is present, but the current real-mode login path uses the FastAPI JWT endpoint.

Before production use, remove plaintext credential handling and mock authentication from production flows, use unique random password salts or a vetted password hashing library, strengthen token and session management, verify server-side authorization for every protected resource, and review database access policies.

## Getting started

### Prerequisites

- Python 3.10+ and pip
- Node.js and npm
- Git

Clone the project:

```bash
git clone https://github.com/jeremiahandrew033/SIH-26128.git
cd SIH-26128
```

### 1. Start the backend

```bash
cd livestock-health-platform/backend
python -m venv venv
```

Activate the virtual environment:

- Windows PowerShell: `venv\Scripts\Activate.ps1`
- Linux/macOS: `source venv/bin/activate`

Copy `.env.example` to `.env`, review the configuration and use a unique JWT secret for your environment. Never commit real secrets.

```bash
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

Backend API documentation: <http://localhost:8000/docs>

### 2. Start the frontend

Open a separate terminal from the repository root:

```bash
cd livestock-health-platform/frontend
npm install
npm run dev
```

Copy `.env.example` to `.env` if needed. Configure the API base URL and demo-mode setting according to your environment. Open the URL printed by Vite.

### 3. Run the standalone scanner

From the repository root:

```bash
cd livestock-ai-health-scanner
python -m venv .venv
```

Activate the new environment and run:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The scanner may download a model on first use. See its [README](./livestock-ai-health-scanner/README.md) for detailed instructions and limitations.

### 4. Backend tests

With the backend virtual environment active:

```bash
cd livestock-health-platform/backend
python -m pytest
```

## Repository structure

```text
SIH-26128/
├── livestock-health-platform/
│   ├── backend/      # REST API, security, schemas, migrations, tests
│   ├── frontend/     # React UI, authentication, role portals
│   ├── ml/           # ML modules and prototypes
│   └── docs/         # Architecture and development phases
└── livestock-ai-health-scanner/
    ├── app.py        # Streamlit scanner
    ├── requirements.txt
    └── README.md
```

## Documentation

- [Platform overview](./livestock-health-platform/README.md)
- [Architecture notes](./livestock-health-platform/docs/architecture.md)
- [Development phases](./livestock-health-platform/docs/development-phases.md)
- [Backend setup](./livestock-health-platform/backend/README.md)
- [Frontend setup](./livestock-health-platform/frontend/README.md)
- [Scanner guide](./livestock-ai-health-scanner/README.md)

Some phase documentation describes earlier milestones or planned components; refer to the source code for the current implementation.

## Limitations and next steps

- This is a development prototype, not a validated medical or veterinary diagnostic device.
- Video-based behavioural screening cannot establish illness or guarantee identity tracking through prolonged occlusion.
- Additional labelled data, model evaluation, end-to-end integration testing and production security hardening are needed.
- Advanced disease prediction, geospatial risk mapping and outbreak analytics are roadmap objectives, not claims of validated deployment.

