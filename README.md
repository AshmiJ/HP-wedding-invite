# Harshit & Prarthi: wedding invitation

## Run it
    npm install
    npm run dev      # http://localhost:3000

## Update the details
Edit **config/wedding.ts**. It holds names, parents, dates, timings, venues, map links,
descriptions, story, gallery and music. Anything in [brackets] is a placeholder.

- **Photos:** add files to `public/images/` and change the path in the config.
  Portraits 3:4, couple 16:9, story 4:3, events 10:9. Compress to under about 400 KB each.
- **Music:** replace `public/audio/background.mp3` (the current one is a generated placeholder).
- **Countdown:** set `date.timeForCountdown` to the muhurat (24h, IST).
- **WhatsApp preview:** replace `public/og.jpg` (1200x630).

## Deploy on Vercel
1. Push this folder to a GitHub repository.
2. On vercel.com choose Add New > Project, import it and click Deploy.
3. Optionally set `seo.siteUrl` to your final address (needed for a custom domain).

WhatsApp caches link previews, so finalise the image and title before sharing widely.
