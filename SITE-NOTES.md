# Site notes — theknottyscientist.ca

- Every page must include the Google Tag Manager snippet for container **GTM-P6JHLJ72**: the head script right after the `<meta charset>` line, and the noscript iframe right after the opening `<body>` tag. Added 2026-12-18 at j's request.
- Pushing to `origin` (GitHub `bfjia/TheKnottyScientistWebsite`, branch `main`) auto-publishes the site.
- Images live in `img/`; logo files are `img/logo*.png`; the link preview image is `img/og-image.jpg`.
- Product cards in `index.html` hard-code prices and Etsy listing links, so update them when listings or prices change.
- `preview/` is a local scratch copy of the redesign and is not committed.
- When a new Etsy listing is published (goes active), add its product card to index.html in the same task (photo, name, short blurb, price, Etsy listing link). Also update cards when a listing is deactivated, renamed or repriced. (j, 2026-12-18)
- Website changes need no approval from j: pushing to main auto-deploys, and j has pre-approved commits and pushes for the website. Keep the GTM-P6JHLJ72 tag on every page. (j, 2026-12-18)

## How to publish a change (written 2026-12-30)

- One static page, no build step: edit `index.html`, check it in a browser, commit, push `main`. Cloudflare serves it within a few minutes.
- Git for Windows is not installed on j's PC. Use the copy bundled with Visual Studio, through a Remote Control session in this folder (the folder-access sandbox can read the repo but pushes were done from the PC). Find it with: `Get-ChildItem "C:\Program Files\Microsoft Visual Studio" -Recurse -Filter git.exe`
- Pass the author on each commit instead of changing global git settings: `git -c user.name="..." -c user.email="..." commit -m "..."`, using the same author as the last commits in `git log`
- Stage only the files you changed, by name. Never stage `preview/`. Never force push.
- Check afterwards: the live page shows the change, the header fits on a phone, and GTM-P6JHLJ72 is still on the page twice (head script and noscript).
- State on 2026-12-30: 12 product cards (Beaker 1842579609 removed after expiring 2026-12-18); prices match the shop's price list. The kidney and uterus singles have no card of their own.
- Contact address on the site is info@theknottyscientist.ca. No record yet that its Zoho alias exists.
- GA4: j still has to add a Google tag with the G- ID inside Tag Manager and publish the container; no record that it was done.
