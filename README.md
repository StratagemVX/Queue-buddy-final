# QueueBuddy (`Queue-buddy-final`)

**Smart Hospital & Clinic OPD Queue Management with Live Wait-Time Estimation.**

A React, TypeScript, Vite, and Tailwind CSS healthcare queue management portal with patient booking, live queue status, doctor consultation controls, an admin panel, and Supabase SQL migrations + Edge Function (`notify-patients`).

> **Status:** Canonical public repository (`npm run build` and built-in Demo Mode queue workflows verified with Playwright captures; live Supabase backend requires project credentials).

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Motivation](#2-problem-statement--motivation)
3. [Proposed Solution & Objectives](#3-proposed-solution--objectives)
4. [Innovation & Product Differentiators](#4-innovation--product-differentiators)
5. [Scope & Functional / Nonfunctional Requirements](#5-scope--functional--nonfunctional-requirements)
6. [Requirements Traceability Matrix](#6-requirements-traceability-matrix)
7. [Complete Feature List & Routes](#7-complete-feature-list--routes)
8. [Technology Stack & Selection Rationale](#8-technology-stack--selection-rationale)
9. [System Architecture & Trust Boundaries](#9-system-architecture--trust-boundaries)
10. [Diagrams](#10-diagrams)
11. [Folder Structure & Module Descriptions](#11-folder-structure--module-descriptions)
12. [Core Algorithms & Wait-Time Formula](#12-core-algorithms--wait-time-formula)
13. [Worked Examples & Queue State Transition](#13-worked-examples--queue-state-transition)
14. [User Guide & Screenshots](#14-user-guide--screenshots)
15. [Network, Realtime & Offline Behavior](#15-network-realtime--offline-behavior)
16. [API Reference & Database Design](#16-api-reference--database-design)
17. [Authentication, Authorization & Secret Management](#17-authentication-authorization--secret-management)
18. [Threat Model & Security Evidence](#18-threat-model--security-evidence)
19. [Privacy, Retention & Error Handling](#19-privacy-retention--error-handling)
20. [Installation, Development & Deployment](#20-installation-development--deployment)
21. [Testing & Measured Performance Results](#21-testing--measured-performance-results)
22. [Baseline vs. QueueBuddy Comparison](#22-baseline-vs-queuebuddy-comparison)
23. [Evaluator Walkthrough & 5-Minute Demo Script](#23-evaluator-walkthrough--5-minute-demo-script)
24. [Evaluation Summary & Viva Notes](#24-evaluation-summary--viva-notes)
25. [Scalability & Commercial Use Cases](#25-scalability--commercial-use-cases)
26. [Limitations, Residual Risks & Troubleshooting](#26-limitations-residual-risks--troubleshooting)
27. [Contributing, License & Attribution](#27-contributing-license--attribution)

---

## 1. Executive Summary

`Queue-buddy-final` digitizes outpatient department (OPD) token queues across three roles: **Patients** (browse departments, book tokens, track live wait times), **Doctors** (`DoctorDashboard.tsx` — call next token, complete consultations, mark no-shows, toggle availability), and **Admins** (`AdminPanel.tsx`). A built-in Demo Mode (`src/lib/demoData.ts`) allows full local exploration without a live Supabase instance.

---

## 2. Problem Statement & Motivation

Physical clinic waiting rooms suffer from opaque wait times, manual token calling, and no remote queue visibility for patients.

---

## 3. Proposed Solution & Objectives

1. **Department & Token Booking (`/departments`, `/book/:departmentId`):** Structured slot and token assignment per doctor.
2. **Live Queue & Wait-Time Board (`/queue-status`):** Real-time token board grouped by doctor.
3. **Doctor & Admin Consoles (`/doctor`, `/admin`):** One-click queue progression (`Call Next`, `Complete`, `Skip`, `No Show`) and patient notifications (`supabase/functions/notify-patients`).

---

## 4. Innovation & Product Differentiators

- **Built-in Zero-Backend Demo Mode (`src/lib/demoData.ts`):** Evaluators can test `/queue-status` and `/doctor` immediately using `localStorage.setItem('mediqueue_demo_mode', 'true')`.
- **Dynamic Wait-Time Estimation (`QueueStatus.tsx`):** Recomputes wait times from each doctor's `avg_consultation_duration` and active/waiting tokens.

---

## 5. Scope & Functional / Nonfunctional Requirements

- **Functional:** 8 primary routes covering patient booking, live queue display, doctor queue controls, and admin management.
- **Nonfunctional:** Responsive layout verified at `1440px` and `390px` with `0` horizontal overflow.

---

## 6. Requirements Traceability Matrix

| Req ID | Requirement | Implementing Module | Verification |
|---|---|---|---|
| `REQ-01` | Live queue board & wait-time calculation | `src/pages/QueueStatus.tsx` | Verified in Demo Mode (`6` in progress, `11` waiting) |
| `REQ-02` | Doctor queue progression (`Call Next` / `Complete`) | `src/pages/DoctorDashboard.tsx` | Verified before/after state (`#3` → `#4`) in Playwright |
| `REQ-03` | Database schema & patient notification function | `supabase/migrations/*.sql`, `functions/notify-patients/` | Inspected; live Supabase execution blocked without env keys |
| `REQ-04` | Production bundle build | `vite.config.ts`, `package.json` | `npm run build` passed (`19.88s`) |

---

## 7. Complete Feature List & Routes

| Route | Component | Purpose |
|---|---|---|
| `/` | `src/pages/Index.tsx` | Landing page and Demo Mode entry |
| `/auth` | `src/pages/Auth.tsx` | Sign-in and registration |
| `/departments` | `src/pages/Departments.tsx` | Browse clinical departments |
| `/book/:departmentId` | `src/pages/BookAppointment.tsx` | Book an appointment token |
| `/dashboard` | `src/pages/Dashboard.tsx` | Patient dashboard |
| `/queue-status` | `src/pages/QueueStatus.tsx` | Live queue board with estimated wait times |
| `/doctor` | `src/pages/DoctorDashboard.tsx` | Doctor queue & consultation controls |
| `/admin` | `src/pages/AdminPanel.tsx` | Administrative management panel |
| `*` | `src/pages/NotFound.tsx` | 404 fallback page |

---

## 8. Technology Stack & Selection Rationale

| Layer | Technology | Rationale |
|---|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, `lucide-react` | Component-driven UI with fast Vite bundling |
| Backend / DB | Supabase (PostgreSQL + Realtime + Auth + Deno Edge Function) | Realtime `postgres_changes` subscriptions and row-level SQL |

---

## 9. System Architecture & Trust Boundaries

- **Client (`src/`):** Connects either to Supabase (`src/integrations/supabase/client.ts`) or local `demoData.ts` when `mediqueue_demo_mode === 'true'`.
- **Database & Edge (`supabase/`):** 4 SQL migrations define tables/policies; `notify-patients/index.ts` handles patient alerts.

---

## 10. Diagrams

```mermaid
flowchart LR
  Patient[Patient UI /queue-status] -->|Realtime / Demo| State[Queue State]
  Doctor[Doctor Panel /doctor] -->|Call Next / Complete| State
  State --> Calc[Wait-Time Calculator]
  Doctor -->|Trigger| Edge[Supabase notify-patients]
```

---

## 11. Folder Structure & Module Descriptions

```text
Queue-buddy-final/
├── public/
├── src/
│   ├── components/
│   ├── hooks/
│   ├── integrations/supabase/
│   ├── lib/demoData.ts          # 8 departments, sample doctors & appointments
│   ├── pages/                   # 9 route pages
│   └── App.tsx
├── supabase/
│   ├── config.toml
│   ├── functions/notify-patients/index.ts
│   └── migrations/              # 4 SQL migration files
├── docs/screenshots/            # Verified desktop & mobile captures
└── package.json
```

---

## 12. Core Algorithms & Wait-Time Formula

In `QueueStatus.tsx` (`calculateWaitTimes`):
- For `in_progress` tokens: $\text{Wait} = 0\text{ min}$.
- For `waiting` tokens:
  $$\text{Position Ahead} = \text{Waiting Ahead} + \begin{cases} 0.5 & \text{if a token is in progress} \\ 0 & \text{otherwise} \end{cases}$$
  $$\text{Estimated Wait (min)} = \text{round}(\text{Position Ahead} \times \text{avg\_consultation\_duration})$$

---

## 13. Worked Examples & Queue State Transition

In Demo Mode on `/doctor` (`Dr. Sarah Johnson`, `avg_consultation_duration = 15 mins`):
- **Before `Call Next`:** Current Patient = `#3`, Waiting Queue = `3` patients (`#4` ~15m, `#5` ~30m, `#6` ~45m).
- **Action:** Click **Call Next** (`callNextPatient()`).
- **After `Call Next`:** Current Patient = `#4`, Waiting Queue = `2` patients (`#5` ~30m, `#6` ~45m), toast `"Calling Token #4 — Demo Patient"`.

---

## 14. User Guide & Screenshots

### 1. Landing Overview (`/`)
![QueueBuddy Overview](docs/screenshots/overview-desktop.png)
*Desktop (`1440×900`) landing page (`/`).*

### 2. Live Queue Status (`/queue-status` in Demo Mode)
![Live Queue Status Desktop](docs/screenshots/queue-status-desktop.png)
*Desktop (`1440×900`) live queue board showing `6` patients currently served and `11` waiting with calculated wait times.*

![Live Queue Status Mobile](docs/screenshots/queue-status-mobile-390.png)
*Mobile (`390×844`) responsive queue board.*

### 3. Doctor Panel Before & After `Call Next` (`/doctor` in Demo Mode)
![Doctor Queue Before](docs/screenshots/doctor-queue-before.png)
*Before clicking `Call Next`: Current Patient `#3`, Waiting Queue `(3)` (`#4`, `#5`, `#6`).*

![Doctor Queue After](docs/screenshots/doctor-queue-after.png)
*After clicking `Call Next`: Current Patient advances to `#4`, Waiting Queue drops to `(2)` (`#5`, `#6`), and toast confirms `"Calling Token #4"`.*

---

## 15. Network, Realtime & Offline Behavior

- In live mode, `QueueStatus.tsx` subscribes to Supabase `postgres_changes` on `appointments`. In Demo Mode, all state transitions run locally in React state with `0` backend dependencies.

---

## 16. API Reference & Database Design

- Schema is defined in `supabase/migrations/` (4 SQL files). Edge Function: `supabase/functions/notify-patients/index.ts`.

---

## 17. Authentication, Authorization & Secret Management

- Supabase Auth (`/auth`) manages user sessions; Demo Mode bypasses auth for `/doctor` and `/queue-status` when `mediqueue_demo_mode === 'true'`. Requires `.env` Supabase URL and anon key for live deployment.

---

## 18. Threat Model & Security Evidence

- Role-gated routes (`/doctor`, `/admin`) redirect unauthenticated users to `/auth` when Demo Mode is off (verified in Playwright before enabling Demo Mode). No external security scan was run.

---

## 19. Privacy, Retention & Error Handling

- Demo Mode uses synthetic fixtures (`src/lib/demoData.ts`). Live mode relies on Supabase PostgreSQL storage.

---

## 20. Installation, Development & Deployment

```bash
npm ci
npm run dev
```

Build and lint:
```bash
npm run build
npm run lint
```

---

## 21. Testing & Measured Performance Results

- `npm ci` — **Passed**
- `npm run build` — **Passed** (`dist/` built in `19.88s`)
- `npm run lint` — **Pre-existing failure** (`17` errors, `16` warnings, including `@typescript-eslint/no-require-imports` in `tailwind.config.ts`)
- Playwright (`/`, `/queue-status`, `/doctor`) — **Passed** (`0` page errors; `0` horizontal overflow at `1440px` and `390px`)

---

## 22. Baseline vs. QueueBuddy Comparison

| Dimension | Manual Paper Queue | QueueBuddy (`Queue-buddy-final`) |
|---|---|---|
| Wait-time visibility | Verbal estimate only | Calculated per doctor & token position |
| Doctor progression | Manual call-out | One-click `Call Next` / `Complete` |

---

## 23. Evaluator Walkthrough & 5-Minute Demo Script

1. Start the app (`npm run dev` or `npm run preview`).
2. Enable Demo Mode in DevTools console (`localStorage.setItem('mediqueue_demo_mode', 'true')`) and reload.
3. Open `/queue-status` to inspect active and waiting tokens.
4. Open `/doctor`, note Current Patient (`#3`) and Waiting Queue (`3`), then click **Call Next** and verify advancement to `#4`.

---

## 24. Evaluation Summary & Viva Notes

Not applicable — no standalone viva document is bundled; see `src/lib/demoData.ts` and `DoctorDashboard.tsx` for implementation details.

---

## 25. Scalability & Commercial Use Cases

Designed for multi-department outpatient clinics; scaling beyond demo mode requires linking a Supabase project and deploying `supabase/functions/notify-patients`.

---

## 26. Limitations, Residual Risks & Troubleshooting

- **Live Supabase flows blocked without `.env`:** Auth, persistence, and `notify-patients` require a configured Supabase project.
- **Minor UI label defect observed:** In `DoctorDashboard.tsx`, doctor name renders as `"Dr. Dr. Sarah Johnson"` because the `"Dr. "` prefix is prepended to a name already starting with `"Dr."`.
- **Pre-existing ESLint errors:** `npm run lint` reports `17` errors in scaffold files.

---

## 27. Contributing, License & Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
