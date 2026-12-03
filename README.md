# Denis Mkopo Chap

Quick car-backed loans and vehicle sales website for Dar es Salaam, Tanzania.
Single static page (`index.html`), no build step. English and Swahili.

- Loan calculator that follows the LBF Excel (EezyTrack sheet), downloadable payment card
- 3-step application form that opens WhatsApp with the details
- Vehicle catalogue with owner login and photo upload (Supabase)
- SEO metadata and structured data

## Before going live
1. In `index.html`, set `PHONE` (digits only, e.g. 2557XXXXXXXX) near the top of the script.
2. Replace `https://www.example.com/` (canonical URL) with the real address.

## Database (Supabase)
1. Run `supabase.sql` in the Supabase SQL Editor.
2. Authentication: turn OFF "Allow new users to sign up", then add the owner user.
3. Copy Project URL and anon key into `SUPABASE_URL` and `SUPABASE_KEY` in `index.html`.
4. Open the site, click "Owner login" in the footer, and add vehicles with photos.

## Deploy
GitHub Pages: Settings > Pages > Source: GitHub Actions (workflow included).

Powered by Denis Jackson.

## Database
Uses the same Supabase project as John Loan Consultant (tables `vehicles`, `leads`, `owners`). Applications are tagged with `source = denis-mkopo-chap`.
Admin: open the site, click "Owner login", then "First time? Create admin", and enter email, password and the one-time setup code.
