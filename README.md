# جذور (Juzoor) — Study Problem Diagnostic Web App

> **نظّم وقتك، افهم نفسك** — An Arabic RTL mobile-first web app that guides students from a visible study problem to ranked probable root causes, compared solutions with expected outcomes, and a small-steps 7-day action plan.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue.svg)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC.svg)](https://tailwindcss.com/)

---

## 📖 Overview

**Juzoor** (Arabic for "Roots") helps secondary-school students (ages 15–18) diagnose the root cause of study problems through a deterministic, branching question flow — no AI, no randomness, no accounts. Every result is explainable, and the user always makes the final decision.

This is the **Web App / PWA version**. For the mobile (APK) version with Capacitor, see [juzoor-study-diagnostic](https://github.com/Koko7777949/juzoor-study-diagnostic).

### Hard Constraints
- ✅ **Deterministic rule engine** — no LLM/AI calls at runtime, no randomness
- ✅ **Every result is explainable** — "ليه ظهر ده؟" buttons on every cause and solution
- ✅ **User always decides** — the app proposes and compares; the user makes the final choice
- ✅ **All content in JSON files** — validated by Zod, separate from code
- ✅ **Arabic RTL mobile-first** — Cairo font, 360px base width, WCAG AA contrast, 44px touch targets

---

## ✨ Features

### Core Diagnostic Flow
- **9 screens**: Welcome → Symptom → Profile → Questions → Causes → Solutions → Scenarios → Plan → Follow-up → Done
- **Branching questions**: Decision-tree entry questions + adaptive loop questions with discrimination-based selection
- **Ishikawa (fishbone) diagram**: Collapsible cause map showing all possible causes with intensity bars
- **Score trajectory chart**: Mini sparkline showing how cause scores evolved across answered questions
- **Review answers**: Jump back to any previously answered question to edit it
- **Five Whys deep-dive**: Optional "نتعمق بـ ليه؟" chain (up to 5 steps)

### Solution Comparison
- **Weighted comparison matrix**: Adjust importance of Effectiveness / Ease / Speed / Fit via sliders
- **Expandable detail cards**: Click "تفاصيل" on any solution for details
- **Side-by-side comparison dialog**: Compare any 2 solutions across all 9 criteria
- **Solution bookmarks**: Bookmark favorite solutions (persist across sessions)
- **Color-coded scores**: Green (≥80), teal (60–79), amber (40–59), gray (<40)

### Plan & Follow-up
- **7-day plan timeline**: Each selected solution gets 7 daily steps (≥20 min each)
- **Daily check-in streak**: Track consecutive completed days with 🔥 indicator
- **Study tips section**: 6 collapsible study tips (Pomodoro, fixed location, sleep, etc.)
- **Plan export**: Save, export as text, share to clipboard, print/PDF, Web Share API
- **Celebration**: Confetti burst + motivational message on plan save

### PWA Features
- 📱 **Installable**: Add to home screen on mobile/desktop
- 🔔 **Install prompt banner**: "نزّل جذور على موبايلك"
- 🌙 **Dark mode toggle**
- ♿ **Accessibility**: Skip-to-content, ARIA, keyboard nav (1-9 keys), WCAG AA
- 🎨 **Gradient backgrounds** + soft shadows + dot pattern
- 🔒 **No accounts, no tracking** — data stays on device

---

## 🏗️ Architecture

```
src/
├── app/
│   ├── layout.tsx          # RTL layout (lang="ar" dir="rtl"), Cairo font
│   ├── page.tsx            # Single-page entry (renders AppShell)
│   └── globals.css         # Theme tokens, gradient utilities, print styles
├── components/
│   ├── juzoor/             # 20 screen + helper components
│   └── ui/                 # shadcn/ui components (New York style)
└── lib/
    ├── engine/             # Deterministic rule engine (pure TS)
    ├── content.ts          # JSON content loader
    └── store.ts            # Zustand store (persisted)

content/
├── study/    # Study domain: 5 symptoms, 7 causes, 11 questions, 3 rules, 13 solutions
├── project/  # Project domain: 3 symptoms, 6 causes, 7 questions, 1 rule, 6 solutions
└── ui/       # UI strings (messages.json, explain.json)
```

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) 18+ or [Bun](https://bun.sh/)

### Installation
```bash
git clone https://github.com/Koko7777949/juzoor-web.git
cd juzoor-web
bun install  # or: npm install
```

### Development
```bash
bun run dev  # or: npm run dev
# Open http://localhost:3000
```

### Build & Production
```bash
bun run lint    # Lint check
bun run build   # Build for production
bun run start   # Start production server
```

---

## 🧪 Worked Example (Acceptance Test)

| Input | Value |
|-------|-------|
| Symptom | `grades_dropped` |
| Profile | `{ minutesPerDay: 30, urgent: false }` |
| Answers | Q1=b, Q2B=b, Q3=a, Q4=d, Q5=b, Q6=b, Q9=b |

| Output | Expected | Verified |
|--------|----------|----------|
| TIME | 90 (high) | ✅ |
| DIST | 67 (medium) | ✅ |
| MOT | 55 (medium) | ✅ |
| S_TIME_2 priority | 75 | ✅ |
| S_TIME_1 priority | 69 | ✅ |
| S_DIST_1 priority | 59 | ✅ |

---

## 🎨 Design System

| Token | Value | Usage |
|-------|-------|-------|
| `--app-primary` | `#0F6766` (teal) | Primary buttons, headers |
| `--app-accent` | `#5FE9B0` (mint) | Highlights, gradients |
| `--app-bg` | `#F8FAFC` | Page background |
| `--app-text` | `#0F71A2` | Primary text |
| `--app-success` | green | Success states |

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|-----------|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript 5 (strict) |
| Styling | Tailwind CSS 4 + shadcn/ui |
| State | Zustand 5 (persist) |
| Validation | Zod 4 |
| Animations | Framer Motion 12 |
| Icons | Lucide React |
| Fonts | Cairo (Google Fonts) |

---

## 📄 License

MIT License — see [LICENSE](LICENSE).

---

## 🔗 Related

- **Mobile (APK) version**: [juzoor-study-diagnostic](https://github.com/Koko7777949/juzoor-study-diagnostic)
- **GitHub Release**: [v1.0.0](https://github.com/Koko7777949/juzoor-web/releases)

---

> **Disclaimer**: This app is not a diagnosis and not a substitute for a professional. If you feel the problem is bigger than expected, talk to someone you trust.
