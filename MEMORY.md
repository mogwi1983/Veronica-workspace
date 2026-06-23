- Wife Katy (born July 14, 1987) is James's "reality anchor"; anniversary October 31, 2014 (12th year in 2026)
- Kids: Anneliese (born March 26, 2017), Harrison (born Sept 21, 2018), Adelyn (born Nov 16, 2020)

## 🏖️ North Star Goal: Beach Summer 2027
- Summer 2027 goal: live on the beach all 12 weeks kids are out of school; requires ~$283K income ($122K gap from $161K)
- Work model: remote AI consulting during kids' sleep/beach playtime; all LifeBook goals filtered through "Does this get me closer to the beach summer?"
- Beach goal is being pressure-tested as a potential mask for deeper needs or values related to self-worth

## 🧠 LifeBook System
- Custom LifeBook system in Supabase (100+ tables) with 12 categories covering all life areas, DB-backed with structured tables
- Three categories in green zone (Love Relationship, Life Vision, Character) requiring maintenance; bottom categories are Emotional Life (6.2), Social Life (6.5), Intellectual Life (6.3)
- Current category scores: Love Relationship (8.7), Life Vision (8.1), Career (7.5), Health & Fitness (6.8), Spiritual Life (7.7), Emotional Life (6.2), Social Life (6.5), Intellectual Life (6.3)

## 💼 Career & Financial
- Career vision: self-employed creating AI solutions for SMBs; recently rebuilt online presence from consultant to builder with three live sites
- Current combined income ~$262K; goals set for 1yr/3yr/5yr/10yr to $1M/yr; next priority is to get first paying user for one of the apps

## 🧠 Psychological Profile
- Self-identified traits: innovative/creative, insecure, passionate, energetic, poor self-worth
- Core driver: defied 10th grade counselor who discouraged college; fuels ambition through proving worth
- Active reframing: shift motivation from proving worth to recognizing intrinsic value; practices morning affirmation "If I accomplish nothing today, am I still worthy?"
- Uses "Want vs Should" as a real-time interrupt when spotting reflexive lying about successes; Katy challenged whether contentment is genuine growth or rationalizing before uncertainty

## 🎯 Habits & Quality of Life
- Gym rhythm needs revival: 40% target (2/4 weekly workouts) with body fat at 17.9% and daily steps averaging only 4,600
- Added guitar practice (5-10 min/day) as new Quality of Life habit
- Spanish at 83% but last session was May 24 — no sessions in 4 weeks; Informatics class at 68%
- Denial Fighter at 37% — stalled

## ℹ️ Health Trends (June 2026)
- Oura sleep trending downward: 7-day avg 70, last 3 days avg 66; resting HR rising from 75 to 80 bpm — physiological red flag correlated with Emotional Life struggles
- June 15–21 data: fluctuating sleep scores (60–85), resting HR (69–81), low HRV (14–23), variable steps (3,228–8,498); best sleep score (85) and highest steps (8,498) on June 21

## 🤖 Agent Stack & Workflow
- James runs 3 agents on VPS: Samantha (chief-of-staff), Hermes (entrepreneur maker), Veronica (life coach) using deepseek-chat model on cowagent framework
- Coaching cadence: weekly sessions with 1-3 action items; monthly deep dive on 1st, quarterly review replacing September monthly, annual review year-end
- Cron schedule: Daily One Thing (7 AM daily), Mid-Week Pulse (Thu 12:30 PM), Weekly Check-in (Sun 11 AM), Nightly Backup (3 AM daily), Monthly Deep Dive (July 1, 12 PM)
- All cron jobs reconfigured as `agent_task` type, automated to pull LifeBook categories, goals, Oura health data, journal entries, and active projects

## ⚙️ Runtime Info
- Current location: Hurst, TX 76054 (Central Standard Time, UTC-6)
- Supabase credentials stored in env: SUPABASE_URL + SUPABASE_SERVICE_ROLE_KEY
- Oura data in `oura_insights` table: 109+ records from Feb 25 to Jun 22, 2026; also discovered 14 tables including journal entries, active projects, and tasks
- GitHub push protection issue resolved by adding `.db*` files to `.gitignore` and removing from git tracking
- Response language matches user's input language by default
