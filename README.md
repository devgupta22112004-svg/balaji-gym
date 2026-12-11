# BALAJI GYM — AI Voice Control Gym Management System

Complete production-ready Gym Management Application built with **React**, **TypeScript**, **Tailwind CSS**, **Supabase (PostgreSQL + Auth + Row Level Security)**, and a local **Node.js + SQLite** API server for immediate offline/local execution.

- **Gym Name:** BALAJI GYM
- **Owner Contact:** 87083 91906
- **Country / Currency:** India / INR (`₹`)
- **Voice Languages:** Hindi, Hinglish, and English

---

## Features

1. **Floating AI Voice Assistant (Every Page)**
   - Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`) + `SpeechSynthesis` voice output, with automatic text-command fallback when browser speech recognition is unavailable.
   - Animated 5-state microphone UI (`Idle`, `Listening`, `Processing`, `Speaking`, `Error`), live transcript, Voice ON/OFF, Mute, Stop Speaking, Language Selector (`hi-IN`, `en-IN`, `en-US`, `auto`), Clear Conversation, and Emergency Voice Stop (`"Stop listening"`).
   - Intent-based NLU engine with multi-turn slot filling, member disambiguation, mandatory voice confirmation before sensitive actions (payments, refunds, deletes, renewals, fee edits), and idempotency keys to prevent duplicate payments.

2. **Full Gym Management Modules**
   - **Dashboard:** Live SQL-backed KPIs (Total, Active, Inactive, Expired members, Monthly & Today's collections, Pending fees, Monthly expenses, Net profit) and interactive Recharts visualizations.
   - **Members:** Add, edit, search, filter, profile photo upload, member details drawer, delete confirmation.
   - **Fees & Payments:** Monthly fee tracker (Paid, Partial, Unpaid, Advance, Refund), payment history, printable receipts, WhatsApp receipt sharing.
   - **Attendance:** Daily check-in with database-enforced duplicate prevention (`UNIQUE(member_id, attendance_date)`), member attendance history, monthly attendance report.
   - **Membership Plans & Renewals:** Monthly, 3 Months, 6 Months, 12 Months, and Custom plans + 1-click renewal desk.
   - **Expenses:** Electricity, Rent, Equipment, Staff Salary, Maintenance, Other.
   - **Reports:** Daily, Weekly, Monthly, Yearly, Custom range, CSV export, and voice readout.
   - **Notifications & WhatsApp:** Expiry alerts, pending fee alerts, renewal reminders, and pre-filled `wa.me` links.
   - **Settings:** Gym details, voice language defaults, and editable WhatsApp templates.

---

## Running Locally (SQLite Backend Mode)

```bash
npm install
npm run dev
```

- Frontend runs on `http://localhost:5173`
- Local SQLite API runs on `http://localhost:4000` (database stored in `server/data/balaji_gym.db`)
- Default seeded local owner login: `owner@balajigym.in` / `Balaji@87083`

---

## Connecting to Supabase (PostgreSQL + Auth + RLS)

1. Create a Supabase project at <https://supabase.com>.
2. Run the SQL migration in [`supabase/migrations/001_initial_schema.sql`](supabase/migrations/001_initial_schema.sql) in the Supabase SQL Editor.
3. Run [`supabase/seed.sql`](supabase/seed.sql) to insert default `gym_settings` and `membership_plans`.
4. Create an admin user in Supabase Authentication -> Users, then insert their `auth.users.id` into `public.admins` with `is_active = true`.
5. Copy `.env.example` to `.env` and configure:
   ```env
   VITE_BACKEND_MODE=supabase
   VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY
   ```
   *(Never place `service_role` keys in frontend `.env` variables.)*

### Optional LLM-Assisted NLU Edge Function
- Deploy `supabase/functions/ai-voice-nlu/index.ts` and configure `OPENAI_API_KEY` as a **Supabase Edge Function Secret** (note: external LLM APIs like OpenAI are paid services depending on your API plan; the built-in Hindi/Hinglish/English deterministic NLU works locally at zero external API cost).

---

## Running Automated Tests

```bash
npm test
npm run build
```
