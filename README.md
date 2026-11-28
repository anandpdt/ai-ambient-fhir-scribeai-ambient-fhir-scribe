# AI Ambient FHIR Scribe

A mobile-first clinical documentation prototype for turning recorded doctor–patient conversations into editable notes and structured HL7 FHIR R4 resources. The repository contains a React/Vite frontend, a FastAPI backend, Supabase authentication/data workflows, a medicine lookup dataset, and a Capacitor Android wrapper.

> **Clinical safety and privacy:** This is a prototype, not a medical device or a substitute for clinician judgment. Transcription, speaker labels, clinical extraction, medication matching, terminology coding, and FHIR resources can be wrong or incomplete. A qualified clinician must review and approve all content before clinical use. Audio, transcripts, and notes may contain sensitive health information; use synthetic data during development and demos.

## Product workflow

The application is organized around a consultation documentation flow:

1. A user records or provides a consultation audio clip from the frontend.
2. The authenticated frontend sends audio to the FastAPI transcription endpoint with a language hint (Hindi, English, or Hinglish).
3. The backend calls the configured Gemini service to transcribe the conversation and request doctor/patient speaker labels.
4. The transcript can be sent to the FHIR extraction flow, which asks a Gemini model to produce structured clinical output and a FHIR bundle.
5. Medication names can be enriched using the included compressed Indian medicine dataset.
6. The frontend presents patient, doctor, and administrator workflows; notes can be reviewed and edited, FHIR data validated, and reports rendered as PDFs.

AI-generated output is a draft. Verify the transcript, diagnosis, medication, dosage, coding, and resource relationships before saving or sharing anything.

## Features present in the source

- Hindi, English, and Hinglish transcription prompts, with doctor/patient speaker-label instructions.
- Clinical-note and FHIR bundle generation endpoints.
- FHIR structure validation with errors and warnings.
- Medicine lookup and medication enrichment using the compressed dataset.
- Supabase JWT verification in protected backend routes and Supabase client authentication in the frontend.
- Doctor, patient, and administrator screens.
- Editable report views, PDF generation, bilingual UI strings, and PWA assets.
- Capacitor Android project for wrapping the web application.

Feature presence in the source does not by itself establish deployment availability, clinical validity, regulatory compliance, or production security.

## Architecture and repository layout

```text
backend/
  main.py                         FastAPI application, middleware, route setup
  requirements.txt                Python dependencies
  render.yaml                     Render service configuration
  data/medicines.csv.gz           Compressed medicine lookup data
  services/
    auth.py                       Supabase JWT verification
    transcription.py              Audio upload and Gemini transcription
    fhir_mapper.py                Structured clinical and FHIR generation
    fhir_validator.py             FHIR bundle checks
    medicine_lookup.py            Local medicine matching/enrichment
frontend/
  src/
    contexts/                     Authentication and language state
    pages/                        Scribe, report, doctor, patient, admin screens
    utils/                        PDF/report helpers
  android/                        Capacitor Android project
  public/                         PWA manifest, icons, service worker
  .env.example                    Client-side development settings template
```

## Technology

| Layer | Main technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, React Router, Tailwind CSS, Recharts |
| Mobile wrapper | Capacitor and Android Gradle project |
| Backend | Python, FastAPI, Pydantic |
| AI services | Google Gemini via the Google GenAI SDK |
| Authentication/data | Supabase Auth and Supabase client integration |
| Clinical data | HL7 FHIR R4 resources and project validation logic |

## Prerequisites

- Python 3.10 or later.
- Node.js 18 or later and npm.
- A Supabase project configured for the application’s schema, roles, and access policies.
- A Gemini API key for transcription and clinical extraction features.
- Android Studio and a supported JDK to build the Capacitor Android application.

Exact minimum versions may depend on the installed environment and current dependency compatibility.

## Local setup

### Backend

From the repository root:

```bash
cd backend
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Create a local `backend/.env` file. Do not commit this file:

```dotenv
GEMINI_API_KEY=your-gemini-api-key
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_JWT_SECRET=your-server-side-jwt-secret
ALLOWED_ORIGINS=http://localhost:5173
```

Start the API from the `backend/` directory:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The root endpoint is `http://localhost:8000/`; the health check is `/health`; interactive OpenAPI documentation is available at `/docs`.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
```

Copy `.env.example` to `.env.local` and fill in local values:

```dotenv
VITE_API_URL=http://localhost:8000/api
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Then start the development server:

```bash
npm run dev
```

Open the URL printed by Vite. Only use the Supabase anon/public client key in `VITE_*` variables. Vite embeds these values in browser assets; never put a Supabase service-role key, JWT signing secret, or other server credential in a frontend variable.

### Android wrapper

The Capacitor project is under `frontend/android/`. Install frontend dependencies and build the frontend first. Then use the checked-in Capacitor configuration and Android Studio/Gradle workflow to sync and build the wrapper. Before distributing an APK, review the Android application ID, network/API endpoint, permissions, app signing, and release configuration. Compiled APKs and signing keys are not included in this repository.

## API overview

The backend registers the following route groups:

| Route group | Purpose |
| --- | --- |
| `POST /api/transcribe/` | Accept an uploaded audio file and a language hint; requires a verified bearer token. |
| `/api/fhir/` | Convert transcript text into structured clinical/FHIR output; see the generated OpenAPI schema for exact request/response fields. |
| `POST /api/fhir/validate` | Validate a submitted FHIR bundle and return validation information. |
| `GET /health` | Basic process health check. |
| `GET /health/detailed` | Detailed backend/dependency status information. |

The current code uses model fallback/retry logic for some Gemini calls. Provider model availability, quotas, response format, network access, and service credentials affect runtime behavior. Consult `/docs` from the running backend for the exact schema in your checked-out version.

## Deployment outline

The repository includes a Render backend definition and Vercel frontend configuration. For your own deployment:

1. Provision Supabase and apply the required schema, roles, and Row Level Security policies.
2. Configure backend secrets in the hosting provider’s secret manager; do not commit them.
3. Set the frontend API URL and Supabase public client configuration in the frontend hosting dashboard.
4. Restrict production CORS origins to the actual frontend and supported app origins.
5. Configure Supabase authentication redirect URLs for the deployed domain.
6. Test authentication, role boundaries, file-size limits, cleanup of uploaded audio, and logging behavior with synthetic data.
7. Review hosting logs to ensure bearer tokens, audio, transcripts, and patient data are not recorded unnecessarily.

The checked-in deployment files are examples/configuration, not a claim that any hosted service is currently available or production-ready.

## Security, privacy, and clinical limitations

- Treat audio, transcripts, clinical notes, and FHIR bundles as sensitive health information.
- Obtain appropriate consent and define retention/deletion practices before collecting real consultations.
- Use synthetic data for development, testing, screenshots, and demos.
- Review Supabase Row Level Security, JWT validation, account-role assignment, admin-management scripts, and all data access paths before deployment.
- Use a narrow CORS allowlist and enforce upload size/type/time limits.
- The current backend middleware logs whether authorization is present and logs request paths/status; inspect and adjust logs to match your privacy and security requirements.
- Confirm temporary audio files are cleaned up for successful and failed requests and that production storage is appropriately protected.
- Validate medication names, dosage, route, frequency, diagnoses, terminology codes, and FHIR references with a qualified clinician.
- FHIR format validation does not establish clinical correctness, interoperability with a specific implementation guide, or regulatory compliance.

## Data and third-party services

This project depends on Google Gemini, Supabase, the included medicine data, FHIR resources/terminology systems, and open-source packages. Review applicable service terms, dataset licenses, privacy terms, attribution, and redistribution conditions before using the software with real patient data or distributing it.

## Contributing

Focused fixes and improvements are welcome. Please use synthetic examples in issues and pull requests. Do not attach patient records, consultation audio, credentials, service logs containing personal information, or production database exports.
