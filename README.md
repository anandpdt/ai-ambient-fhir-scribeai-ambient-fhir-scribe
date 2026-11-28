# AI Ambient FHIR Scribe

A mobile-first clinical documentation prototype for turning recorded consultations into editable notes and HL7 FHIR R4 resources. Includes a React/Vite frontend, FastAPI backend, Supabase workflows, and Capacitor Android wrapper.

> Clinical safety: this prototype is not a medical device or a substitute for clinician judgment. Transcription, coding, medication details, and generated resources can be wrong. A qualified clinician must review outputs before clinical use. Use synthetic data for development.

## Highlights

- Hindi, English, and Hinglish consultation transcription through the configured Gemini service.
- Editable clinical notes and FHIR R4 bundle generation/validation.
- Doctor, patient, and administrator interface flows using Supabase.
- Medicine lookup dataset and PDF report generation.
- PWA assets and Capacitor Android project.

## Layout

```text
backend/                       FastAPI application and services
backend/data/                  Compressed medicine lookup data
frontend/src/                  React application
frontend/android/              Capacitor Android project
frontend/.env.example          Client configuration template
```

## Requirements

- Python 3.10+
- Node.js 18+ and npm
- Supabase project
- Gemini API key
- Android Studio and supported JDK to build Android

## Local development

### Backend

```bash
cd backend
python -m venv .venv
pip install -r requirements.txt
```

Create a local `backend/.env` (never commit it) with `GEMINI_API_KEY`, `SUPABASE_URL`, `SUPABASE_JWT_SECRET`, and `ALLOWED_ORIGINS`. Then start:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Health check: `http://localhost:8000/health`; API docs: `/docs`.

### Frontend

```bash
cd frontend
npm install
```

Copy `.env.example` to `.env.local`, set API and Supabase client values, then run `npm run dev`. Never put service-role keys or server secrets in `VITE_*` variables: Vite bundles these values into browser assets. Use only the public Supabase anon key on the client.

### Android

After installing frontend dependencies, build the web app and use the Capacitor/Android Studio workflow to sync and build `frontend/android/`. Review app IDs, signing, API URL, and permissions before creating a release. No compiled APK is included.

## Deployment

The repository includes Render backend and Vercel frontend configuration. Set secrets in hosting dashboards, restrict CORS to production origins, and configure the frontend API URL and Supabase redirects. The configuration is a starting point, not proof that a deployment is currently available or secure.

## Privacy and security

Consultation audio, transcripts, and notes can contain sensitive health data. Use synthetic data for demos. Before handling patient information, review consent, access controls, retention, encryption, audit logs, Supabase RLS policies, JWT verification, CORS, and hosting logs. Do not commit environment files, keys, signing material, patient records, or audio.

## License

Review the project license and applicable terms for Gemini, Supabase, datasets, and coding systems before deployment or redistribution. FHIR conformance alone does not establish clinical correctness or regulatory compliance.
