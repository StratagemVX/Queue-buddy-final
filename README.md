# QueueBuddy (`Queue-buddy-final`)

A React + TypeScript + Vite hospital/clinic appointment and queue management web application with Supabase SQL migrations and an Edge Function (`notify-patients`).

> **Status:** Canonical public repository (`npm run build` verified passing). Requires a configured Supabase project for live database, authentication, and Edge Function calls.

---

## Table of Contents

- [Overview](#overview)
- [Implemented Routes](#implemented-routes)
- [Supabase Backend](#supabase-backend)
- [Project Structure](#project-structure)
- [Setup & Run](#setup--run)
- [Verification & Blockers](#verification--blockers)
- [Attribution](#attribution)

---

## Overview

`Queue-buddy-final` provides patient appointment booking, live queue status tracking, role-based authentication, a doctor dashboard, and an admin panel, backed by Supabase PostgreSQL migrations and the `notify-patients` Edge Function.

---

## Implemented Routes

| Route | Component | Purpose |
|---|---|---|
| `/` | `src/pages/Index.tsx` | Landing page |
| `/auth` | `src/pages/Auth.tsx` | Sign-in and registration |
| `/departments` | `src/pages/Departments.tsx` | Browse clinical departments |
| `/book/:departmentId` | `src/pages/BookAppointment.tsx` | Book an appointment for a department |
| `/dashboard` | `src/pages/Dashboard.tsx` | Patient dashboard |
| `/queue-status` | `src/pages/QueueStatus.tsx` | Live queue status view |
| `/doctor` | `src/pages/DoctorDashboard.tsx` | Doctor queue & consultation dashboard |
| `/admin` | `src/pages/AdminPanel.tsx` | Administrative management panel |
| `*` | `src/pages/NotFound.tsx` | 404 fallback page |

---

## Supabase Backend

- **Migrations (`supabase/migrations/`):** 4 SQL migration files including schema setup, admin/doctor features, and seed data.
- **Edge Function (`supabase/functions/notify-patients/index.ts`):** Patient notification handler.

---

## Project Structure

```text
Queue-buddy-final/
├── public/
├── src/
│   ├── components/
│   ├── pages/              # Index, Auth, Departments, BookAppointment, Dashboard, QueueStatus, DoctorDashboard, AdminPanel, NotFound
│   ├── App.tsx
│   └── main.tsx
├── supabase/
│   ├── config.toml
│   ├── functions/notify-patients/index.ts
│   └── migrations/         # 4 SQL migrations
├── package.json
└── README.md
```

---

## Setup & Run

```bash
npm ci
# Configure Supabase environment variables (.env) before running live flows
npm run dev
```

Other scripts:
```bash
npm run build
npm run lint
npm run preview
```

---

## Verification & Blockers

- `npm ci` — **Passed**
- `npm run build` — **Passed** (`dist/` built in `19.88s`)
- `npm run lint` — **Pre-existing failure** (`17` errors, `16` warnings, including `@typescript-eslint/no-require-imports` in `tailwind.config.ts`)
- Live auth, booking, and Edge Function flows — **Blocked** in this audit without a linked Supabase project and environment keys.

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
