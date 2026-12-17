# Mobile Application Architecture (iOS & Android)

## 1. Platform & Tech Stack
- **Frontend:** React Native or Flutter (single codebase for iOS & Android)
- **State Management:** Zustand / Redux Toolkit (React Native) or Riverpod / Bloc (Flutter)
- **Backend & Database:** Firebase / Supabase (Auth, PostgreSQL/Firestore, Cloud Functions)
- **Wearables & GPS Integrations:** Apple HealthKit, Google Health Connect, Garmin Connect, Strava API

## 2. Core Features
1. **Runner Profile & Onboarding**
   - Captures age, gender, experience, current abilities, and race goals.
   - Auto-calculates training paces and heart rate zones.
2. **Workout Tracking & GPS**
   - Live run tracking (distance, pace, splits, elevation, heart rate).
   - Automatic sync from smartwatches and wearables.
3. **Adaptive Coaching Feedback Engine**
   - Compares actual workout data against prescribed targets.
   - Flags overtraining/fatigue indicators (elevated resting HR, pace drift).
   - Generates post-run insights and weekly plan adjustments.
4. **Performance Dashboard**
   - Weekly mileage adherence, CTL/ATL/TSB (fitness vs. fatigue trends), and race-time predictor.

## 3. Core Data Models
- **User:** `id`, `age`, `gender`, `experience_level`, `vo2max_est`, `max_hr`, `resting_hr`
- **TrainingPlan:** `id`, `user_id`, `goal_race`, `race_date`, `target_time`, `phase`
- **Workout:** `id`, `plan_id`, `date`, `type`, `target_distance`, `target_pace`, `actual_distance`, `actual_pace`, `avg_hr`, `rpe`, `notes`
- **Feedback:** `id`, `workout_id`, `summary`, `adherence_score`, `next_step_recommendation`
