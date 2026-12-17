# Mobile Application Architecture

## 1. Current Production Stack (Option 1 — Static GitHub Pages)
- **Entry Point:** Single self-contained `index.html`
- **Frontend:** React 18, Babel standalone, Tailwind CSS (loaded via CDN)
- **Persistence:** Browser `localStorage` (`mt_profile`, `mt_logs`, `mt_weeks`, `mt_days`, `mt_strength_checks`)
- **Hosting:** Public GitHub Pages (`main` branch, `/ (root)`)

## 2. Implemented Features
- **Dashboard / Home:** Coach feedback engine, mileage totals, strength/cross-training counts, average RPE, recent workout feed.
- **16-Week Plan + Daily Mon–Sun View (P1-A):** Expandable weekly cards with Mon–Sun workout slots, daily checkboxes, and Week 16 race-week taper schedule.
- **Strength & Mobility Checklists (P1-C):** 3 Masters 65+ routines (*Lower Body & Bone Density*, *Core & Hip Stability*, *Post-Run Mobility & Recovery*) with tap-to-log completion.
- **Custom Workout Logger:** Log Run, Strength, or Cross-Train sessions (date, type, distance, duration, avg HR, RPE, notes).
- **Karvonen HR Zones:** Editable Max HR and Resting HR with live Zone 1–5 calculations.

## 3. Future Production Upgrade Path (Phase 3)
- **Framework:** Vite + React (or React Native / Flutter for native iOS & Android builds)
- **Backend:** Firebase or Supabase (Auth, PostgreSQL/Firestore, cross-device cloud sync)
- **Integrations:** Apple HealthKit, Google Health Connect, Garmin Connect, Strava API

## 4. Core Data Models
- `User`: `id`, `age`, `gender`, `experience_level`, `max_hr`, `resting_hr`
- `TrainingPlan`: `id`, `user_id`, `goal_race`, `race_date`, `target_time`, `phase`
- `Workout`: `id`, `plan_id`, `date`, `category`, `type`, `distance`, `duration`, `avg_hr`, `rpe`, `notes`
- `StrengthCheck`: `template_id`, `exercise_id`, `completed`
