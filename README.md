# جذور (Juzoor) — Web Application

> **A web-based study problem diagnostic tool for Arabic-speaking students**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue.svg)](https://www.typescriptlang.org/)

---

## 📌 About This Repository

This is the **web application** version of Juzoor. It runs in any modern browser and is designed for desktop and mobile web browsing.

> Looking for the **mobile app (APK)** version? → [juzoor-study-diagnostic](https://github.com/Koko7777949/juzoor-study-diagnostic)

### Key Differences from the Mobile Repo

| Feature | Web App (this repo) | Mobile App (juzoor-study-diagnostic) |
|---------|--------------------|---------------------------------------|
| Platform | Browser (desktop + mobile web) | Android APK via Capacitor |
| Build | `next build` (standalone server) | `next build` (static export) + Capacitor |
| PWA manifest | ❌ Not included | ✅ Installable PWA |
| Install prompt | ❌ No install banner | ✅ "نزّل التطبيق" banner |
| Viewport | Standard (zoomable) | App-like (no zoom, viewport-fit cover) |
| Capacitor | ❌ Not used | ✅ Configured for APK |
| Mobile config | ❌ None | ✅ `next.config.mobile.ts` |
| App icons | ❌ No PWA icons | ✅ 192px + 512px maskable icons |
| Deployment | Web server (Vercel, etc.) | APK file distribution |

---

## 📖 What is Juzoor?

**Juzoor** (Arabic: جذور, meaning "Roots") is an Arabic RTL web application that guides secondary-school students (ages 15–18) from a visible study problem (e.g., "my grades dropped") through branching questions to ranked probable root causes, then to compared solutions with expected outcomes, and finally to a small-steps 7-day action plan.

### Core Principles
- **Deterministic** — same answers always produce the same results (no AI, no randomness)
- **Explainable** — every cause and solution has a "ليه؟" (Why?) explanation
- **User decides** — the app proposes and compares; the user makes the final choice
- **Private** — no accounts, no names, no tracking; data stays in the browser

---

## ✨ Features

### Diagnostic Flow (9 Screens)
1. **Welcome** — consent + domain selection (study vs project)
2. **Symptom** — pick the visible problem
3. **Profile** — daily time, urgency, team status
4. **Questions** — up to 10 branching questions with keyboard shortcuts
5. **Causes** — ranked root causes with Ishikawa diagram + trajectory chart
6. **Solutions** — weighted comparison matrix + side-by-side dialog + bookmarks
7. **Scenarios** — best/expected/worst per solution
8. **Plan** — 7-day timeline with check-in streak + study tips
9. **Follow-up + Done** — review + journey summary with animated stats

### Key Capabilities
- 🌳 **Branching questions** with If/Else rule engine (deterministic)
- 🐟 **Ishikawa (fishbone) diagram** — collapsible cause map
- 📊 **Score trajectory chart** — SVG sparkline showing score evolution
- ✏️ **Review answers** — edit any previous answer; engine recomputes
- 🔍 **Five Whys** — deep-dive chain for disambiguating close causes
- ⚖️ **Weighted solution comparison** with live re-ranking
- 🔄 **Side-by-side dialog** — compare 2 solutions across 9 criteria
- ⭐ **Solution bookmarks** — persist across sessions
- 📅 **7-day plan** with daily check-in + streak indicator (🔥)
- 💡 **6 study tips** (Pomodoro, spaced repetition, etc.)
- 📤 **Export** — text, print/PDF, clipboard share
- 🌙 **Dark mode** toggle
- ♿ **Accessibility** — skip-to-content, ARIA, keyboard nav, WCAG AA
- 🎨 **Gradient backgrounds** + soft shadows + dot pattern
- 🔒 **No accounts, no tracking** — 100% client-side

---

## 🏗️ Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| Next.js | 16 | App Router framework |
| TypeScript | 5 | Type-safe JavaScript |
| Tailwind CSS | 4 | Utility-first styling |
| shadcn/ui | New York | Component library |
| Zustand | 5 | State management (persisted) |
| Zod | 4 | Content validation |
| Framer Motion | 12 | Animations |
| Lucide React | — | Icons |
| Sonner | — | Toast notifications |
| Cairo | Google Fonts | Arabic typography |

---

## 🚀 Quick Start

### Prerequisites
- [Node.js](https://nodejs.org/) 18+ or [Bun](https://bun.sh/)

### Install & Run
```bash
# Clone this repo
git clone https://github.com/Koko7777949/juzoor-web.git
cd juzoor-web

# Install dependencies
bun install

# Start dev server
bun run dev

# Open http://localhost:3000
```

### Production Build
```bash
bun run build    # Build
bun run start    # Start production server
bun run lint     # Lint check
```

---

## 📁 Project Structure

```
juzoor-web/
├── src/
│   ├── app/
│   │   ├── layout.tsx          # RTL layout, Cairo font
│   │   ├── page.tsx            # Entry point (renders AppShell)
│   │   └── globals.css         # Theme tokens, gradients, print styles
│   ├── components/
│   │   ├── juzoor/             # 19 app components
│   │   │   ├── app-shell.tsx          # Main router
│   │   │   ├── welcome-screen.tsx     # Consent + domain selection
│   │   │   ├── symptom-screen.tsx     # Problem picker
│   │   │   ├── profile-screen.tsx     # User profile questions
│   │   │   ├── question-screen.tsx    # Q&A with keyboard nav
│   │   │   ├── causes-screen.tsx      # Results dashboard
│   │   │   ├── why-chain-screen.tsx   # Five Whys
│   │   │   ├── solutions-screen.tsx   # Comparison + bookmarks
│   │   │   ├── scenarios-screen.tsx   # Best/Expected/Worst
│   │   │   ├── plan-screen.tsx        # 7-day plan + tips
│   │   │   ├── followup-screen.tsx    # Diagnosis recap + follow-up
│   │   │   ├── done-screen.tsx        # Journey summary + stats
│   │   │   ├── cause-card.tsx         # Animated cause cards
│   │   │   ├── cause-trajectory-chart.tsx  # SVG sparkline
│   │   │   ├── ishikawa-diagram.tsx   # SVG fishbone
│   │   │   ├── celebration-burst.tsx  # Confetti
│   │   │   ├── error-boundary.tsx     # Error boundary
│   │   │   ├── support-note.tsx      # Support message
│   │   │   └── animated-number.tsx   # Count-up animation
│   │   └── ui/                  # shadcn/ui base components
│   └── lib/
│       ├── engine/              # Deterministic rule engine
│       │   ├── types.ts         # TypeScript interfaces
│       │   ├── schemas.ts       # Zod validation
│       │   ├── rules.ts         # If/Else evaluation
│       │   ├── score-causes.ts  # Cause scoring
│       │   ├── select-question.ts  # Question selection
│       │   ├── stop.ts          # Stop conditions
│       │   ├── score-solutions.ts  # Solution scoring
│       │   ├── explain.ts       # Explanation templates
│       │   └── index.ts         # Public API
│       ├── content.ts           # JSON loader
│       └── store.ts            # Zustand store
├── content/
│   ├── study/    # Study domain (5 symptoms, 7 causes, 13 solutions)
│   ├── project/  # Project domain (3 symptoms, 6 causes, 6 solutions)
│   └── ui/       # UI strings
├── public/       # Static assets (logo.svg, robots.txt)
├── prisma/       # Database schema (optional)
└── package.json
```

---

## 🧪 Verification

The deterministic engine reproduces the spec's worked example exactly:

| Input | Value |
|-------|-------|
| Symptom | grades_dropped |
| Profile | 30 min/day, not urgent |
| Answers | Q1=b, Q2B=b, Q3=a, Q4=d, Q5=b, Q6=b, Q9=b |

| Result | Expected | Status |
|--------|----------|--------|
| TIME | 90 (high) | ✅ |
| DIST | 67 (medium) | ✅ |
| MOT | 55 (medium) | ✅ |
| S_TIME_2 | priority 75 | ✅ |
| S_TIME_1 | priority 69 | ✅ |
| S_DIST_1 | priority 59 | ✅ |

---

## 🎨 Design System

### Colors
| Token | Hex | Usage |
|-------|-----|-------|
| Primary | `#0F6766` | Buttons, headers, icons |
| Accent | `#5FE9B0` | Highlights, success |
| Background | `#F8FAFC` | Page background |
| Text | `#0F71A2` | Body text |
| Secondary | `#4647B8` | Secondary text |

### Typography
- **Font**: Cairo (Arabic + Latin)
- **Direction**: RTL (`dir="rtl"`)
- **Touch targets**: ≥44px

---

## 🔒 Privacy

- ✅ **No accounts** — fully anonymous
- ✅ **No names or email** — nothing identifiable collected
- ✅ **Data on device** — stored in browser localStorage
- ✅ **No tracking** — zero analytics, zero third-party scripts
- ✅ **Research export is opt-in** — user must consent + click export
- ✅ **"امسح بياناتي" button** — wipes all local data instantly

---

## 🌐 Domains

### Study (دراسة ومذاكرة)
- **5 symptoms**: grades dropped, homework undone, don't understand, forget in exam, can't start
- **7 causes**: understanding, time management, distraction, study method, sleep, exam anxiety, motivation
- **11 questions**: 4 entry (branching) + 7 loop (adaptive)
- **3 rules**: support note, sleep urgency, study method
- **13 solutions** with 7-day Kaizen steps each

### Project (مشاريع وفرق)
- **3 symptoms**: project late, unorganized team, don't know where to start
- **6 causes**: task splitting, roles, communication, time estimation, clarity, procrastination
- **7 questions** + **1 rule** (alone flag) + **6 solutions**

---

## 📜 License

MIT License — see [LICENSE](LICENSE).

---

## 👤 Author

**Koko7777949**

---

## 🔗 Related

- **Mobile (APK) version**: [juzoor-study-diagnostic](https://github.com/Koko7777949/juzoor-study-diagnostic)

---

## 🙏 Acknowledgments

- Built with [Z.ai Code](https://chat.z.ai)
- UI components by [shadcn/ui](https://ui.shadcn.com/)
- Icons by [Lucide](https://lucide.dev/)
- Font: [Cairo](https://fonts.google.com/specimen/Cairo)

---

> **Disclaimer**: This app is not a medical or psychological diagnosis. If you feel the problem is bigger than expected, talk to someone you trust — your family, a teacher, or your school counselor.
