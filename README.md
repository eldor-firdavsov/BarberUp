<div align="center">

# 💈 BarberUp

**Book a barber in a few taps, right inside Telegram.**

A Telegram Mini App that connects clients with barbershops: find a barber on the map, pick a time, and get every booking update as a Telegram message.

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
<img src="https://img.shields.io/badge/Telegram_Mini_App-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Mini App" />
<img src="https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white" alt="Leaflet" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />

</div>

## ✨ Features

### 👤 Clients
- **Barbers on a map**: browse barbershops near you on an interactive Leaflet map
- **Booking flow**: pick a service, a barber and a free time slot
- **Live booking status** that updates in realtime, plus reschedule and cancel
- **Guest booking and tracking** without creating a full account

### ✂️ Barbers
- **Dashboard** with booking analytics
- **Schedule calendar** and an appointments list
- **Walk-in bookings** for clients who come in without an appointment
- **Client list** with each client's history

### 🤖 Telegram integration
- Sign-in and **phone verification through Telegram** (OTP)
- **Instant notifications** to both the client and the barber on every status change, sent by a database trigger so none are missed
- **Accept / Reject buttons** right inside the barber's "new booking" message (handled by a Telegram webhook)
- **Reminders 30 minutes** before each appointment
- Interface in **Uzbek and Russian**

## 🧱 Architecture

```
Telegram ──► Mini App (React + Vite) ──► Supabase (Postgres, Auth, Realtime, RLS)
   ▲                                            │
   │                                            ▼ DB triggers
   └──────────── Edge Functions ◄───────────────┘
                 • telegram-notify   (all booking notifications)
                 • telegram-webhook  (Accept / Reject callbacks)
                 • booking-reminder  (30-minute reminders)
```

## 🚀 Run it locally

```bash
git clone https://github.com/eldor-firdavsov/BarberUp.git
cd BarberUp
npm install
npm run dev
```

Create a `.env` file:

```env
VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
VITE_SUPABASE_FUNCTIONS_URL=...
VITE_TELEGRAM_BOT_USERNAME=...
```

The Edge Functions need `TELEGRAM_BOT_TOKEN`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` and `MINI_APP_URL` set as Supabase secrets. The database schema is in [`supabase/schema.sql`](supabase/schema.sql) and [`supabase/migrations`](supabase/migrations).
