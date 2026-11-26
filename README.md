# Shri Radha Raman Juu — Complete Website & PWA (v3)

## Features Included
- Apple iOS Glassmorphism + 4 Devotional Themes
- Live YouTube Shorts & Instagram Reels Auto-Sync + Direct Embed Player
- Live Cloud Darshan Gallery & Digital Haziri (Supabase)
- Upcoming Utsav & Ekadashi Live Countdown + Daily Braj Pad/Vichar
- Rich WhatsApp/Instagram Link Previews (Open Graph) + Google Site Verification
- 108-Bead Digital Naam Jap Mala + Live Vrindavan IST Clock & 5 Aarti Timings

## Quick Setup
1. Upload all 8 files (`index.html`, `logo.jpg`, `manifest.json`, `sw.js`, `robots.txt`, `sitemap.xml`, `supabase_setup.sql`, `README.md`) to your GitHub repo root.
2. Run `supabase_setup.sql` in Supabase -> SQL Editor, and paste your `SUPABASE_URL` and `SUPABASE_KEY` inside `index.html`.
3. For **Automatic YouTube Shorts Sync**: Paste your YouTube Channel ID (`UC...`) in `DEFAULT_YT_CHANNEL_ID` inside `index.html` (or in Admin -> Auto-Sync).
4. For **Automatic Instagram Reels Sync**: Connect `@radha_raman_juu.darshan` on free **Behold.so**, copy the JSON feed URL, and paste it in `DEFAULT_IG_FEED_URL` inside `index.html`.
5. You can also paste any Reel/Short link directly from **Admin -> Reel/Short** for instant publishing!
