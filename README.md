<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=32&pause=1000&color=7C3AED&center=true&vCenter=true&width=700&lines=AI+Event+Organizer;Discover.+Create.+Manage+Events.;Powered+by+Next.js+%26+AI" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://nextjs.org"><img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" /></a>
  <a href="https://react.dev"><img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" /></a>
  <a href="https://tailwindcss.com"><img alt="Tailwind" src="https://img.shields.io/badge/Tailwind-4-38B2AC?logo=tailwind-css&logoColor=white" /></a>
  <a href="https://convex.dev"><img alt="Convex" src="https://img.shields.io/badge/Convex-DB-FF6B35" /></a>
  <a href="https://clerk.com"><img alt="Clerk" src="https://img.shields.io/badge/Clerk-Auth-6C47FF" /></a>
  <a href="https://ai.google.dev"><img alt="Gemini" src="https://img.shields.io/badge/Gemini-AI-4285F4?logo=google" /></a>
</p>

<p align="center">
  A full-stack AI-powered event platform: discover events near you, create your own with AI,
  register with QR tickets, and manage check-ins from one dashboard.
</p>

---

## ✨ Features

### For attendees

- 🔍 Discover featured, local, and popular events
- 🗺️ Browse by city, state, or category
- 🎟️ Register in a few clicks and get a QR ticket
- 📱 View and cancel tickets in "My Tickets"
- 🎯 Personalized onboarding (location + interests)

### For organizers

- 🤖 Create events with AI from one sentence
- 🖼️ Pick cover images from Unsplash
- 🎨 Custom theme colors (Pro)
- 📊 Dashboard: capacity, check-ins, revenue, time left
- 📋 Attendee list with search and tabs
- 📷 QR scanner for check-in at the door
- 📤 Export registrations to CSV
- 🗑️ Delete events and registrations

### Platform

- 🔐 Auth with Clerk
- ⚡ Real-time data with Convex
- 💳 Freemium model (1 free event, Pro for more)

---

## 🛠️ Tech stack

| Layer | Tech |
|---|---|
| Frontend | Next.js 16, React 19, Tailwind CSS 4, shadcn/ui |
| Backend | Convex |
| Auth | Clerk |
| AI | Google Gemini (gemini-2.0-flash) |
| Images | Unsplash API |
| QR | react-qr-code, html5-qrcode |

---

## 🚀 Getting started

### 1. Install

```bash
npm install
```

### 2. Environment variables

Create a `.env` file in the project root:

```env
# Deployment used by `npx convex dev`
CONVEX_DEPLOYMENT=

NEXT_PUBLIC_CONVEX_URL=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

CLERK_JWT_ISSUER_DOMAIN=

NEXT_PUBLIC_UNSPLASH_ACCESS_KEY=

GEMINI_API_KEY=
```

### 3. Run Convex

```bash
npx convex dev
```

### 4. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## 📜 Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start dev server |
| `npm run build` | Build for production |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |

---

## 📁 Project structure

```
app/          # Next.js routes (public, auth, main)
components/   # UI components
convex/       # Database schema and server functions
hooks/        # React hooks
lib/          # Utilities and data
public/       # Static assets
```

---

## 📄 License

This project is for learning and personal use.
