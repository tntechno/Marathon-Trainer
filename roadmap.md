# Marathon Trainer — Feature Roadmap

Status legend: `[x]` Implemented | `[ ]` Planned

## Priority 1: Core Daily Usability (Static `index.html`)
- [x] **P1-A: Daily Workout View (Mon–Sun)** — Expandable daily workout slots with completion checkboxes inside every week of the 16-week plan.
- [x] **P1-C: Strength & Mobility Checklist Templates** — Guided Masters 65+ routines (*Lower Body & Bone Density*, *Core & Hip Stability*, *Post-Run Mobility & Recovery*) with one-tap session logging.
- [ ] **P1-B: Data Backup (Export / Import JSON & CSV)** — Prevent data loss from `localStorage`, transfer workouts between iPhone and Android, and export to Excel.
- [ ] **P1-D: Edit / Delete Logged Workouts** — Fix typos or remove test entries directly from the workout feed.

## Priority 2: High-Value Analytics & Coaching
- [ ] **P2-A: Automated Pace & HR Zone Compliance** — Compare actual run pace and avg HR against Zone 2–5 targets and flag drift.
- [ ] **P2-B: Morning Readiness Check-In (Autoregulation)** — 3-field prompt (*Resting HR, Sleep Quality, Leg Soreness*) recommending keep/modify/swap decisions.
- [ ] **P2-C: Weekly Mileage & Trend Charts** — Visual bar/line charts comparing Planned vs. Actual weekly miles, strength sessions, and resting HR trends.
- [ ] **P2-D: Race-Day Fueling & Taper Countdown** — Enter target race date to unlock a countdown, hydration/gel reminders, and race-week checklist.

## Priority 3: Cloud Sync & Wearable Integrations (Beyond Static Hosting)
- [ ] **P3-A: Cloud Sync & User Accounts** — Automatic real-time sync across iPhone, Android, and desktop (Firebase / Supabase).
- [ ] **P3-B: Wearable & GPS Integrations** — Apple HealthKit, Google Health Connect, Garmin Connect, and Strava API sync.
- [ ] **P3-C: Live GPS Run Tracking** — In-app audio cues, live pace/splits, and route mapping.
- [ ] **P3-D: Advanced Fitness/Fatigue Modeling** — CTL/ATL/TSB load charts and dynamic marathon finish-time predictor.
