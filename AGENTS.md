# Sister Reset
Build an installable mobile-first PWA for two sisters. Pink, burgundy, cream, rounded cards. Start December 2026; ongoing monthly challenges. Use Next.js and Supabase Auth, Postgres, private Storage; deploy on Vercel. No paid services without owner approval.
## Default habits
- Eat primarily whole foods
- No sugary treats or drinks
- Drink 2 liters of water
- Exercise for 30 minutes
- Read 10 pages
- No phone for the first 30 minutes of the morning
- Send a daily picture
- Complete a daily check-in
- Stretch for 10 minutes
- No phone 30 minutes before bed
- Journal every day
## Requirements
Today: editable habits, daily completion, rest days, no punitive streaks. Progress: both sisters' daily and monthly history. Diary: private shared photos and captions. Chat: private messages. Us: weekly reflections, monthly challenge settings, configurable reminders. Journal entries private to author by default. Each user signs in separately; pair via expiring single-use invitation, maximum two members. Use row-level security on every user table and private storage policies; never expose service role keys. Dates use user's local calendar. Preserve historical habit records when editing. Include account deletion and photo deletion. Reminders require opt-in; explain iOS web push installation requirements and provide fallback.
## Delivery
Implement actual backend, not simulated sharing. Include migrations, environment example, setup instructions, manifest and icons, tests for two-account isolation, invitation reuse, progress sync, photo access and private journals. Run build and tests. Document unverified features and deployment prerequisites. Do not claim deployment until a real URL and end-to-end tests exist.
