# ARV Alaya Kalaikoodam — Worker Payroll (PWA)

A self-contained Progressive Web App. No build step, no server-side code —
just static files. All worker/pay data is stored locally on the device
(`localStorage`), never uploaded anywhere.

## What's in this folder

```
index.html          the entire app (UI, logic, styling)
manifest.json        PWA manifest (name, icons, theme colour, display mode)
service-worker.js    offline caching of the app shell
icons/
  favicon-16.png
  favicon-32.png
  apple-touch-icon.png     180×180, used on iOS home screen
  icon-192.png              192×192, standard app icon
  icon-512.png               512×512, standard app icon
  icon-maskable-192.png      192×192, safe-zone padded for Android adaptive icons
  icon-maskable-512.png      512×512, safe-zone padded for Android adaptive icons
```

## Deploying it

A PWA needs to be served over **HTTPS** (or `localhost`) for install and the
service worker to work — opening `index.html` directly via `file://` will run
the app fine, but skips install prompts and offline caching.

Easiest free options, all "drag the folder in, done":

- **Netlify Drop** — netlify.com/drop → drag this folder in.
- **Vercel** — `vercel deploy` from inside this folder (needs the Vercel CLI).
- **GitHub Pages** — push this folder to a repo, enable Pages on the branch.
- **Cloudflare Pages** — drag-and-drop deploy, same idea.

Whatever host you use, keep all the files in the same relative layout shown
above — `manifest.json` and `service-worker.js` must sit next to `index.html`,
and `icons/` must stay a subfolder, since the paths inside those files are
relative.

## Installing on a phone

- **Android (Chrome)** — open the deployed URL → menu (⋮) → "Install app" /
  "Add to Home screen".
- **iPhone (Safari)** — open the deployed URL → Share button → "Add to Home
  Screen". (iOS ignores `manifest.json` for some things, which is why
  `apple-touch-icon.png` and the `apple-mobile-web-app-*` meta tags in
  `index.html` are there as well.)

Once installed it opens full-screen (no browser bar), has the ARV temple logo
as its icon, and works fully offline for everyday use — adding workers,
filling in the pay sheet, exporting Excel. The **PDF export** and **Add via
Photo** features need an internet connection the first time in a session
(PDF export loads a small rendering library from a CDN; the photo feature
calls Claude's API), but everything else works offline.

## Notes on the icons

The app icon is cropped straight from your ARV letterhead artwork
(`PDF_format.png`), with the white background keyed out to transparent and
placed on the brand maroon (`#4A0A0D`). If you'd rather use a different crop
or background colour, regenerate the six files in `icons/` and keep the same
filenames/sizes — nothing else needs to change.

`manifest.json` and `index.html` reference the icons as plain external file
URLs (e.g. `icons/icon-512.png`), not inline base64 data — that's what
PWABuilder and app-store packaging expect. This means the `icons/` folder
must be deployed alongside `index.html` and `manifest.json`, in the same
relative layout as this zip. If you unzip and open `index.html` directly
from disk (`file://`) some tools may still flag the icons as unreachable —
that's a `file://` limitation, not a bug in these files; deploying to any
HTTPS host (see above) resolves it.
