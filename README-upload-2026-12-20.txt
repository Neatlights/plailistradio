PLAILIST RADIO WEBSITE — UPLOAD SHEET
Dec 20, 2026

Data: SPL .plg generated Dec 20, 2026 11:00 AM EST,
10,436 songs, runs through Jan 19, 2027 10:58 AM EST.
Manual refresh: generate a fresh 30-day .plg, hand it to
Muse, get a fresh plailist-data.json, replace that one file.

Files in this zip:
  index.html              the site
  plailist-data.json      30 days of playlist data
  channel92-hd3-wltj.png  Channel 92 HD3 logo
  CNAME                   plailistradio.com

Paul's steps:
1. Namecheap: buy plailistradio.com, privacy on.
2. Namecheap email forwarding: questions@plailistradio.com
   redirects to Paul's work email.
3. GitHub (Neatlights account): new public repo, upload
   these files to the root, Settings > Pages > deploy from
   main branch root, custom domain plailistradio.com,
   enforce HTTPS once the certificate lands.
4. Namecheap DNS: A records @ to GitHub Pages
   185.199.108.153 / 185.199.109.153 /
   185.199.110.153 / 185.199.111.153,
   CNAME www to neatlights.github.io.

Site carries: tomorrow's full playlist, artist search for
the next 7 days, top 20 most played this week, now-playing
ticker, Nicole coming soon, no-Listen-Live licensing note,
questions@plailistradio.com.
