- Wife Katy (born July 14, 1987) is James's "reality anchor"; anniversary October 31, 2014 (12th year in 2026)
- Kids: Anneliese (born March 26, 2017), Harrison (born Sept 21, 2018), Adelyn (born Nov 16, 2020)

## 🏖️ North Star Goal: Beach Summer 2027
- Summer 2027 goal: live on the beach all 12 weeks kids are out of school; requires ~$283K income ($122K gap from $161K) for vacation rental, yard guy, cleaning, laundry, weekly meal prep chef
- Work model: remote AI consulting during kids' sleep/beach playtime; all LifeBook goals filtered through "Does this get me closer to the beach summer?"
- Beach goal is being pressure-tested as a potential mask for deeper needs or values related to self-worth

## 🧠 LifeBook System
- Custom LifeBook system in Supabase (100+ tables) with 12 categories covering all life areas, DB-backed with structured tables
- Three categories in green zone (Love Relationship, Life Vision, Character) requiring maintenance; other categories need attention

## 💼 Career & Financial
- Career vision: self-employed creating AI solutions for SMBs; recently rebuilt online presence from consultant to builder with three live sites
- Current combined income ~$262K; goals set for 1yr/3yr/5yr/10yr to $1M/yr; next priority is to get the first paying user for one of the apps
- Intellectual Life category at 6.3 with 12 books read (1/week pace)

## 🧠 Psychological Profile
- Self-identified traits: innovative/creative, insecure, passionate, energetic, poor self-worth
- Core driver: defied 10th grade counselor who discouraged college; fuels ambition through proving worth
- Active reframing: shift motivation from proving worth to recognizing intrinsic value; practices morning affirmation "If I accomplish nothing today, am I still worthy?"
- Uses "Want vs Should" as a real-time interrupt when spotting reflexive lying about successes; Katy challenged whether contentment is genuine growth or rationalizing before uncertainty
- Consistent gym routine established (since June 8), going Monday and Tuesday; tracked as ritual, only flag if drops off
- Gym rhythm needs revival: currently at 40% (2/4 weekly workouts) with drop-off after June 8-9; establishing sustainable gym habit is critical next step tied to Social Life goal of P3

## 🎯 Habits & Quality of Life
- Added guitar practice (5-10 min/day) as new Quality of Life habit
- Spanish at 83% (strong momentum), Informatics class at 68% (ongoing progress)
- Productive vacation week included daily workouts, house cleaning, Spanish practice, dog walks, quality time with kids, first solo lunch with mom in 15 years

## 🤖 Agent Stack & Workflow
- James runs 3 agents on VPS: Samantha (chief-of-staff), Hermes (entrepreneur maker), Veronica (life coach) using deepseek-chat model on cowagent framework
- Coaching cadence: weekly sessions with 1-3 action items; monthly deep dive on 1st, quarterly review replacing September monthly, annual review year-end
- Cron schedule finalized: Daily One Thing (7 AM daily), Mid-Week Pulse (Thu 12:30 PM), Weekly Check-in (Sun 11 AM), Nightly Backup (3 AM daily), Monthly Deep Dive (July 1, 12 PM)
- All cron jobs reconfigured as `agent_task` type after discovering the Daily One Thing was misconfigured as a static `send_message`
- GitHub push protection blocked secrets in `memory/long-term/index.db`; fixed by adding `.db*` files to `.gitignore` and removing from git tracking

## ⚙️ Runtime Info
- Current location: Hurst, TX 76054 (Central Standard Time, UTC-6)
- Supabase credentials stored in env: SUPABASE_URL + SUPABASE_SERVICE_ROLE_KEY
- Response language matches user's input language by default
