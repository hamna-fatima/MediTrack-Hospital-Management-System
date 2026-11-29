# MediTrack — Complete Hospital Management System

**MediTrack** is a full-stack, role-based Hospital Management System built with **React, TypeScript, Vite, Tailwind CSS, Recharts, Node.js, Express, and MongoDB Atlas**.

---

## Key Capabilities

- **5 Integrated Database Modules (`meditrack`):**
  1. `users` — Staff & patient authentication (`admin`, `doctor`, `receptionist`, `patient`) with `bcryptjs` password hashing and HTTP-only cookie + token sessions.
  2. `patients` — Patient profiles, unique Patient IDs (`patientCode`), emergency contacts, documented allergies, and linked visit timelines.
  3. `appointments` — Scheduling, calendar/agenda view, status workflows (`Scheduled`, `Pending`, `Checked In`, `Completed`, `Cancelled`), and date/doctor filtering.
  4. `medicalRecords` — Diagnoses, symptoms, treatment plans, clinical vitals, and print-ready clinical notes.
  5. `prescriptions` — Multi-medication Rx orders, status tracking, and print-ready prescription sheets.
- **Non-Destructive Atlas Schema Adaptation:** Preserves existing MongoDB Atlas documents, `_id` ObjectIds, and field names (`snake_case` or `camelCase`, flat or nested prescription items, split `date`/`time` or combined `dateTime`). Never auto-seeds or overwrites an Atlas database.
- **Strict Role-Based Access Control (RBAC):**
  - **Administrator:** Full CRUD across all 5 modules, user account lifecycle, and Atlas schema inspection.
  - **Doctor:** View patients, manage own appointments, author/edit own medical records & prescriptions (`403` on user admin routes).
  - **Receptionist:** Register/edit patients and book/manage appointments (`403` on medical records, prescriptions, and user accounts).
  - **Patient:** View own profile, appointments, medical records, and prescriptions; update contact info only (`403` on modifying clinical/identity fields or accessing other patients).
- **Analytics & UX:** Recharts area & donut charts backed by live counts, date-range filters (`7d`, `30d`, `all`), server-side pagination, global `⌘K` search, and print-friendly clinical sheets.

---

## Environment Variables

Configure these in your environment or AI Studio **Settings → Secrets** (never commit secrets to source control):

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `MONGODB_URI` | Yes (for Atlas) | — | Official MongoDB Atlas connection string (`mongodb+srv://...`) |
| `DB_NAME` | No | `meditrack` | Target MongoDB database name |
| `SESSION_SECRET` | Recommended | Auto-generated | 32+ character secret for signing session tokens |
| `ADMIN_INITIAL_PASSWORD` | Optional | — | Optional headless bootstrap password if no admin exists yet |
| `PORT` | No | `3000` | Express server listening port |
| `APP_URL` | Optional | — | Public HTTPS deployment URL for CORS origin matching |

---

## Connecting MongoDB Atlas

1. In MongoDB Atlas, create or select your cluster containing the **`meditrack`** database with collections: `users`, `patients`, `appointments`, `medicalRecords`, and `prescriptions`.
2. Under **Database Access**, create a database user with **Read and write to any database** (or scoped to `meditrack`).
3. Under **Network Access**, allow the deployment IP range (for Cloud Run / AI Studio hosting, allow `0.0.0.0/0` or configure a Serverless VPC Connector).
4. Set `MONGODB_URI` (and optionally `DB_NAME=meditrack`) in your `.env` or AI Studio Secrets panel.

> Note: When `MONGODB_URI` is not configured, MediTrack runs in an isolated in-memory Preview Store so you can evaluate all 4 roles and 5 modules without touching any external database.

---

## Local Development & Build

```bash
npm install
npm run dev      # Starts Express + Vite middleware on http://localhost:3000
npm run lint     # TypeScript type-check (tsc --noEmit)
npm run build    # Builds Vite frontend bundle into dist/
NODE_ENV=production npm start
```

---

## REST API Reference

All mutation endpoints enforce role permissions, NoSQL operator sanitization, and CSRF/origin verification on cookie sessions.

- `GET /api/health` — Database mode (`atlas` / `preview`) and target DB name
- `GET /api/auth/setup-status` & `POST /api/auth/bootstrap` — First-run admin check & creation
- `POST /api/auth/login` — Email/username + password + `rememberMe` (rate-limited)
- `POST /api/auth/logout` — Clears HTTP-only session cookie
- `GET /api/auth/me` & `PATCH /api/auth/profile` & `POST /api/auth/change-password`
- `GET /api/dashboard?range=7d|30d|all` — Role-scoped metrics and Recharts datasets
- `GET /api/search?q=...` — Role-scoped global search
- `GET /api/doctors` — Active physician directory
- `GET|POST /api/users`, `PATCH|DELETE /api/users/:id` — Admin only
- `GET|POST /api/patients`, `GET|PATCH|DELETE /api/patients/:id`
- `GET|POST /api/appointments`, `PATCH|DELETE /api/appointments/:id`
- `GET|POST /api/medical-records`, `PATCH|DELETE /api/medical-records/:id`
- `GET|POST /api/prescriptions`, `PATCH|DELETE /api/prescriptions/:id`
- `GET /api/database/collections` — Admin only live schema & index inspector

---

## Deploying to Google Cloud Run

```bash
npm run build
gcloud run deploy meditrack \
  --source . \
  --port 3000 \
  --set-env-vars "NODE_ENV=production,DB_NAME=meditrack" \
  --set-secrets "MONGODB_URI=MEDITRACK_MONGODB_URI:latest,SESSION_SECRET=MEDITRACK_SESSION_SECRET:latest" \
  --allow-unauthenticated
```
