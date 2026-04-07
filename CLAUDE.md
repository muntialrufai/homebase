# Homebase — Project Rules for Claude

## What this project is
A Danish family household app ("Homebase") for organizing tasks, shopping lists, kids' chores/points, meal planning, price tracking, and more. The original prototype is a single HTML file (`homebase.html`, 2298 lines). We are migrating it to a structured Expo (React Native) codebase.

**Language:** Danish UI strings throughout. Keep all user-facing text in Danish unless told otherwise.

---

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Expo (Expo Router, file-based routing) |
| Language | TypeScript (strict) |
| Styling | React Native StyleSheet + theme object (no styled-components) |
| State | Zustand |
| Web support | react-native-web (same codebase, no separate web app) |
| Navigation | Expo Router (tabs + stack) |
| Backend | TBD — not yet decided |

---

## Folder structure

```
homebase/
├── app/                        # Expo Router — every file = a route
│   ├── (auth)/
│   │   ├── login.tsx
│   │   └── signup/
│   │       ├── step1.tsx       # Account creation
│   │       ├── step2.tsx       # Household setup (opret/deltag)
│   │       └── step3.tsx       # Plan selection (gratis/basis/premium/familie)
│   ├── (tabs)/
│   │   ├── _layout.tsx         # Bottom nav (4 tabs: Hjem, Indkøb, Priser, Mig)
│   │   ├── index.tsx           # Home screen
│   │   ├── shop.tsx            # Shopping list
│   │   ├── prices.tsx          # Price catalog
│   │   └── me.tsx              # Profile & settings
│   ├── kids.tsx                # Børnepoint screen
│   ├── notes.tsx               # Notes screen
│   ├── calendar.tsx            # Calendar screen
│   ├── meals.tsx               # Meal plan screen
│   ├── cleaning.tsx            # Cleaning schedule
│   ├── birthdays.tsx           # Birthdays screen
│   ├── wishlist.tsx            # Wishlist screen
│   └── admin.tsx               # Admin screen (hidden unless isAdmin)
├── components/                 # Shared UI — keep small and single-purpose
│   ├── Card.tsx
│   ├── TopBar.tsx
│   ├── BottomNav.tsx
│   ├── Modal.tsx
│   ├── Badge.tsx
│   ├── Row.tsx
│   └── Toast.tsx
├── constants/
│   └── colors.ts               # All design tokens (maps from CSS vars in homebase.html)
├── hooks/
│   ├── useTheme.ts             # Dark mode toggle
│   └── useAuth.ts              # Auth state
├── store/
│   └── app.ts                  # Zustand store (tasks, shop list, kids, etc.)
└── CLAUDE.md                   # This file
```

---

## Screens (mapped from homebase.html)

| HTML id | Expo route | Notes |
|---|---|---|
| `s-login` | `(auth)/login` | Apple + Google + email/pass |
| `s-signup` | `(auth)/signup/step1–3` | 3-step flow |
| `s-welcome` | inline after signup | Confetti + household code |
| `s-onboard` | inline after welcome | 3-slide onboarding |
| `s-home` | `(tabs)/index` | Stats, shortcuts, tasks, shopping preview, kids preview |
| `s-shop` | `(tabs)/shop` | Full shopping list |
| `s-prices` | `(tabs)/prices` | Price catalog with category filter |
| `s-me` | `(tabs)/me` | Profile, settings, dark mode, language, plan |
| `s-kids` | `kids` | Lucas + Emma points (hardcoded names → configurable) |
| `s-notes` | `notes` | |
| `s-calendar` | `calendar` | |
| `s-meals` | `meals` | |
| `s-cleaning` | `cleaning` | |
| `s-bdays` | `birthdays` | |
| `s-wishlist` | `wishlist` | |
| `s-admin` | `admin` | Only visible when `isAdmin === true` |

---

## Design tokens (from CSS vars in homebase.html)

Map these to `constants/colors.ts`:

```
--bg, --white, --border, --text, --text2, --text3, --shadow
--blue, --blue-bg, --blue-lt
--green, --green-bg, --green-lt
--purple, --purple-bg, --purple-lt
--amber, --amber-bg, --amber-lt
--pink, --pink-bg, --pink-lt
--teal, --teal-bg, --teal-lt
--rose, --rose-bg, --rose-lt
```

Dark mode variants exist for all of the above — use a `dark: {}` nested object in the theme.

Font: **Outfit** (weights 400, 500, 600, 700, 800, 900).

---

## Navigation rules

- **Mobile:** Bottom nav with 4 tabs (+ Admin tab when `isAdmin`)
- **Desktop (web, ≥901px):** Left sidebar replaces bottom nav
- **Tablet (501–900px):** Same as mobile but wider frame

---

## Subscription plans

| Key | Price | Notes |
|---|---|---|
| `free` | 0 kr/md | Basic features |
| `basis` | 10 kr/md | Price tracking, 14-day trial |
| `premium` | 16 kr/md | Full features, 14-day trial |
| `familie` | 25 kr/md | Shared household, 14-day trial |

---

## State (Zustand store shape — from homebase.html globals)

```ts
{
  user: { name, email, avatar, isAdmin, plan },
  household: { id, name, memberCount },
  tasks: Task[],
  shopList: ShopItem[],
  kids: Kid[],          // each has name, points, tasks[]
  darkMode: boolean,
  language: string,     // 'da' default
}
```

---

## Rules

- Do not add features beyond what exists in `homebase.html` unless explicitly asked.
- Do not create new files speculatively — only create what is needed for the current task.
- Do not add comments unless the logic is non-obvious.
- Do not add error handling for impossible scenarios.
- Keep components small. If a component exceeds ~150 lines, consider splitting it.
- All user-facing strings stay in Danish.
- Admin features must be gated behind `user.isAdmin`.
- The `homebase.html` file is the source of truth for UI and behavior until the migration is complete.

---

## Git

- Remote: https://github.com/muntialrufai/homebase
- Branch strategy: `main` = stable, feature branches for each screen/component
- Original prototype is preserved in the initial commit on `main`
