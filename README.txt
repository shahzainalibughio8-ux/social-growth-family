# Social Growth Family — AI-ready website starter

This is a mobile-friendly website starter. It includes a creator AI studio, creator registration form, learning/community sections, and a secure server-side AI function template.

## Important truth
The AI and registration are **not live until you configure Supabase and an AI provider key**. This ZIP does not contain API credentials, hosting, a database, payment processing, or guaranteed income. Do not publish it as a fully working service before setup and testing.

## Free/low-cost setup
1. Create a Supabase project at https://supabase.com (check current free-tier limits and terms).
2. In Supabase, open SQL Editor and run `supabase/migrations/001_creators.sql`.
3. Install Supabase CLI on a computer to deploy the Edge Function. Mobile-only setup may be difficult; use Supabase's current dashboard/CLI instructions or a trusted computer.
4. Get an AI API key from the provider you choose. Check its current free quota, country availability, rate limits and terms; free usage can change.
5. Set secrets for the Edge Function:
   - `GEMINI_API_KEY` = your private AI API key
   - `GEMINI_MODEL` = a currently supported Gemini model name
   Never put the private key in HTML, GitHub, screenshots or public chat.
6. Deploy `creator-ai` to Supabase.
7. In `index.html`, set `SUPABASE_URL` and `SUPABASE_ANON_KEY` to the Supabase project URL and public anon/publishable key. The anon key is intended for browser use only when Row Level Security is configured. Never use the service-role key.
8. Host the static website on a free static host such as GitHub Pages. Check the host's current terms and limits.
9. Test registration and AI requests yourself. Add rate limiting, abuse monitoring, privacy notice, deletion/contact process, and stronger bot protection before inviting the public.

## Database privacy
The included SQL enables Row Level Security and permits public INSERT only. It does not permit visitors to read the registration table. Do not add public SELECT policies just to make a directory; use a separate public profile table with moderation and explicit opt-in.

## Owner earnings (not automatic)
Possible later income sources:
- Clearly labelled sponsored creator spotlights.
- Optional paid featured listings after you have real traffic.
- Relevant affiliate links with disclosure.
- Display ads only after the advertising provider approves the site.
No earnings are guaranteed. Start by building a useful, safe audience. Never sell followers, likes, comments, or guaranteed views. Do not mislead visitors about paid placement.

## Still needed before a real launch
- Owner authentication and private admin dashboard.
- Moderation/report/block process and spam controls.
- Privacy policy, terms, contact email, age/safety policy.
- Rate limits and usage caps for AI so one visitor cannot consume your entire quota.
- Payment provider and tax/legal checks for your country before taking payments.
- Backup and deletion process for submitted personal data.

## Files
- `index.html`: responsive website front end.
- `supabase/migrations/001_creators.sql`: database table and restrictive row-level security.
- `supabase/functions/creator-ai/index.ts`: AI API call runs server-side; secret stays off the public page.
