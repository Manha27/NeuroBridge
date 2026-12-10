# NeuroBridge

A frontend prototype of a dementia-care platform with three role-based portals (patient, caregiver, doctor).

NeuroBridge explores how one app could connect a person with early-stage dementia, their caregiver and their doctor. It is a **frontend-only prototype**: there is no backend, all data is demo data, and state is kept in the browser's `localStorage`. It is not a medical device and makes no clinical decisions.

## What it does

### Patient portal
Deliberately simple, with large controls and few choices.

- **Dashboard**: today's medicines, appointments and messages
- **Medicines**: today's schedule; mark a dose as taken
- **Voice reminders**: an active medicine reminder is read aloud with the browser's Speech Synthesis API and repeats until it is acknowledged
- **Journal**: memory journal entries with mood and an optional photo
- **People**: familiar people with their relationship, phone number and a short audio description
- **Games**: a memory-matching game; scores are saved
- **SOS**: one tap raises an alert (with a beep) that every open portal sees at once

### Caregiver portal
- **Dashboard**: patient status, medicines due and alerts, including the SOS banner
- **Location**: a safe-zone (geofence) view with an adjustable radius, a location-sharing toggle and location history. **The location data is simulated**; it does not use device GPS.
- **Medicines, appointments, messages**: medicine compliance, booking appointments, and messaging the doctor
- **Care plan**: tick off tasks in the care plan the doctor published
- **Wellbeing**: a caregiver burnout self-check that records scores over time

### Doctor portal
- **Patients**: patient registry, searchable by name or diagnosis stage
- **Patient profile**: cognitive scores, notes, prescriptions and decision-support output (see below)
- **Analytics**: Recharts charts for risk levels, support groups and MMSE trend (demo data)
- **Telemedicine**: a **mock** consultation screen (call timer, video toggle, session notes). There is no real video call.
- **Appointments and messages**

## Decision-support rules

`src/utils/predictionLogic.js` holds simple, transparent **rule-based** functions. They are thresholds, not a trained ML model:

| Function | Rule |
|---|---|
| `predictRisk(mmse, cdr)` | Low: MMSE ≥ 26 and CDR ≤ 0.5. Moderate: MMSE 20–25. Otherwise High. |
| `getMonitoringFrequency(age, cdr)` | Daily if age ≥ 80 or CDR ≥ 2; Weekly if age ≥ 70 or CDR ≥ 1; otherwise Monthly |
| `getVulnerabilityFlag(ses, cdr)` | Flags extra support when SES ≥ 4 and CDR ≥ 1 |
| `getExerciseRecommendation(educ, mmse)` | Simpler exercises when education ≤ 10 years or MMSE ≤ 20 |
| `getSupportLevel(cluster)` | Maps a support group label to a description |

The patient records in `src/data/patientsData.js` use dementia-study style fields (age, education years, SES, MMSE, CDR). Their support group labels (Low / Moderate / High Support) are **stored with the demo data**, not computed in the app.

These thresholds are illustrative. They are not clinically validated and must not be used for real decisions. A real version would need a model trained and validated on a proper dataset, with clinical review.

## How it works

- **State:** one React Context (`src/context/AppContext.jsx`) holds the app data, the logged-in user, SOS state and the active reminder.
- **Persistence:** state is saved to `localStorage` (`neurobridge_db`, `nb_users`, `neurobridge_sos_active`, `neurobridge_sos_data`, `neurobridge_active_reminder`).
- **Cross-tab sync:** a `storage` event listener updates the other open tabs, so an SOS raised in a patient tab shows up immediately in a caregiver or doctor tab. This is how the "real-time" demo works without a server.
- **Auth:** demo-only. Users and passwords are stored in plain text in `localStorage`, so there is no real security. New users can sign up; a caregiver or doctor links to a patient by patient ID.
- **Routing:** React Router, with one route per portal page and a shared layout (sidebar, top bar, SOS banner, reminders).

## Tech stack

React 19 · Vite · React Router 7 · Tailwind CSS 4 · Recharts · Framer Motion · Lucide icons · ESLint

## Project structure

```
src/
├── App.jsx                 routes
├── main.jsx
├── index.css
├── components/
│   └── SharedLayout.jsx    sidebar, top bar, SOS banner, voice reminders
├── context/
│   └── AppContext.jsx      global state, localStorage persistence, cross-tab sync
├── data/
│   ├── initialData.js      seed data (medicines, messages, geofence, care plan...)
│   └── patientsData.js     demo patient records for the doctor portal
├── pages/
│   ├── LandingPage.jsx
│   └── LoginPage.jsx       login and sign-up
├── portals/
│   ├── patient/            Dashboard, Medicines, Journal, People, Games, SOS
│   ├── caregiver/          Dashboard, Location, Medicines, Messages, Appointments, Careplan, Wellbeing
│   └── doctor/             Dashboard, Patients, PatientProfile, Appointments, Messages, Telemedicine, Analytics
└── utils/
    └── predictionLogic.js  rule-based decision-support functions
```

## Run it

Requires Node.js 20.19+ or 22.12+ (needed by Vite 8).

```bash
git clone https://github.com/Manha27/neurobridge.git
cd neurobridge
npm install
npm run dev
```

Open http://localhost:5173.

Other scripts: `npm run build`, `npm run preview`, `npm run lint`.

## Demo accounts

All demo accounts use the password `demo123`.

| Role | Email | Name |
|---|---|---|
| Patient | patient@demo.com | Ramesh Sharma |
| Caregiver | caregiver@demo.com | Priya Sharma (daughter) |
| Doctor | doctor@demo.com | Dr. Ananya Mehta |

To see the SOS flow, log in as the patient in one tab and as the caregiver in another, then press SOS.

Clearing the site's browser storage resets the demo.

## Limitations

- No backend: data lives in one browser and is not shared between devices.
- Demo authentication only; passwords are stored in plain text.
- Location, telemedicine and analytics trends use simulated data.
- The risk rules are hand-written thresholds, not a validated model.
- No automated tests yet.

## Next steps

- A backend (e.g. Supabase or FastAPI + PostgreSQL) with real authentication and role-based access
- Real device location with consent, and server-side geofence alerts
- Replace the threshold rules with a model trained and evaluated on a public dementia dataset, with documented metrics
- Component and end-to-end tests
