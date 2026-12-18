# Site notes — theknottyscientist.ca

- Every page must include the Google Tag Manager snippet for container **GTM-P6JHLJ72**: the head script right after the `<meta charset>` line, and the noscript iframe right after the opening `<body>` tag. Added 2026-12-18 at j's request.
- Pushing to `origin` (GitHub `bfjia/TheKnottyScientistWebsite`, branch `main`) auto-publishes the site.
- Images live in `img/`; logo files are `img/logo*.png`; the link preview image is `img/og-image.jpg`.
- Product cards in `index.html` hard-code prices and Etsy listing links, so update them when listings or prices change.
- `preview/` is a local scratch copy of the redesign and is not committed.
- When a new Etsy listing is published (goes active), add its product card to index.html in the same task (photo, name, short blurb, price, Etsy listing link). Also update cards when a listing is deactivated, renamed or repriced. (j, 2026-12-18)
- Website changes need no approval from j: pushing to main auto-deploys, and j has pre-approved commits and pushes for the website. Keep the GTM-P6JHLJ72 tag on every page. (j, 2026-12-18)
