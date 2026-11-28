# AI Ambient FHIR Scribe

A mobile-first clinical documentation prototype for turning recorded consultations into editable clinical notes and HL7 FHIR R4 resources. The project includes a React/Vite frontend, a FastAPI backend, Supabase-based authentication/data workflows, and an Android wrapper built with Capacitor.

> **Clinical safety:** This is a software prototype, not a medical device or a substitute for clinician judgment. Transcription, coding, medication details, and generated FHIR resources can be incorrect. A qualified clinician must review and approve all content before clinical use. Do not use real patient information in development or demonstration environments unless the environment has been reviewed and approved for that data.

## Highlights

- Hindi, English, and Hinglish consultation transcription through the configured Gemini service.
- Structured, editable note sections and FHIR R4 bundle generation/validation.
- Doctor, patient, and administrator interface flows backed by Supabase.
- Medicine lookup using the included compressed dataset.
- PDF report generation, PWA assets, and Capacitor Android project.

## Repository layout

```text
backend/
  main.py                 FastAPI application and routes
  services/               Transcription, FHIR mapping/validation, auth, medicine lookup
  data/                   Compressed medicine lookup data
frontend/
  src/                    React application, screens, contexts, and UI
  android/                Capacitor Android project
  .env.example            Local configuration template
```

## Prerequisites

- Python 3.10 or later.
- Node.js 18 or later and npm.
- A Supabase project for authentication and persisted application data.
- A Gemini API key for AI transcription/extraction features.
- Android Studio and a supported JDK only if building the Android wrapper.

## Local development

### Backend

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Create `backend/.env` locally (never commit it) with the server-side settings:

```dotenv
GEMINI_API_KEY=your-gemini-api-key
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_JWT_SECRET=your-server-side-jwt-secret
ALLOWED_ORIGINS=http://localhost:5173
```

Start the API:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The health endpoint is `http://localhost:8000/health`; OpenAPI docs are at `http://localhost:8000/docs`.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
```

Copy `.env.example` to `.env.local`, then configure the local API and Supabase project values. Start the Vite development server:

```bash
npm run dev
```

Do not place service-role keys, JWT secrets, or other server credentials in `VITE_*` variables; Vite embeds those values into browser assets. Only use the Supabase anon key intended for client use.

### Android wrapper

The repository contains the Capacitor Android project in `frontend/android/`. First install frontend dependencies and build the web app, then use the project’s Capacitor configuration and Android Studio/Gradle workflow to sync and build. Review application IDs, signing configuration, API URL, and permissions before producing a release build. No compiled APK is included in this source repository.

## Deployment overview

The project includes a Render service definition for the backend and Vercel configuration for the frontend. Configure secrets in the corresponding hosting dashboards, use a narrow production CORS origin allowlist, and set the frontend API URL to the deployed backend. Review the Supabase redirect URLs and database policies for your deployment.

Deployment configuration is a starting point, not proof that a hosted instance is currently available or secure. Review and test your own environment before use.

## Privacy and security considerations

- Consultation audio, transcripts, and clinical notes can contain highly sensitive health information.
- Use synthetic data for local development and demos.
- Establish appropriate consent, retention, access control, encryption, audit logging, and incident-response practices before handling patient data.
- Review Supabase Row Level Security policies, JWT verification, CORS, and hosting logs for your environment.
- Never commit `.env` files, API keys, signing keys, patient records, or captured consultation audio.

## License and third-party services

Review the repository’s license and the terms for Gemini, Supabase, the medicine dataset, and all coding systems/data sources before deployment or redistribution. FHIR is a data exchange standard; FHIR conformance alone does not establish clinical correctness or regulatory compliance.
