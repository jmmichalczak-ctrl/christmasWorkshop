# Upcyclingowe woreczki na prezenty · 13.12

Landing page for the Shvoov eco deco sewing workshop (Sunday 13.12.2026, 18:00–20:00, Stary Mokotów, Warsaw).
A static site: one `index.html` plus images. No build step.

## Files

- `index.html`: the whole page (PL/EN, intro animation, all sections, payments)
- `og.jpg` (1200×630, 250 KB): link preview photo for Facebook, Messenger, WhatsApp, Instagram DMs
- `favicon.svg`, `favicon-32.png`: browser tab icon
- `apple-touch-icon.png` (180×180): iPhone home-screen icon
- `icon-192.png`, `icon-512.png`, `site.webmanifest`: Android icons
- `vercel.json`: cache settings for Vercel

## Deploy: GitHub → Vercel

1. Push this folder to a GitHub repo (files at the repo root, next to this README).
2. vercel.com → Add New → Project → pick the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
4. Deploy. Vercel gives you an address like `https://woreczki.vercel.app`.

## Link preview photo

The `og:image` tags point at the photo in this GitHub repo
(`https://raw.githubusercontent.com/jmmichalczak-ctrl/christmasWorkshop/main/og.jpg`),
so the preview works on WhatsApp and Facebook as soon as the site is deployed. The repo must stay public for that.

Optional after deploying: switch those tags to `https://YOUR-DOMAIN/og.jpg` and add
`<meta property="og:url" content="https://YOUR-DOMAIN/">`.

Facebook remembers old previews: paste the link into https://developers.facebook.com/tools/debug/ and click **Scrape Again**.

## Settings (bottom of `index.html`)

```js
const CONFIG = {
  formUrl: "https://docs.google.com/forms/d/e/1FAIpQLScKmAbgfXxMPyteS39YnZMbFQTlBawP_mftSyrzZGQUyKGWgA/viewform",
  spotsTotal: 6,
  spotsLeft: 6,             // ← change as people pay
  eventStart: "2026-12-13T18:00:00+01:00",
  payRef: { pl: "WORECZKI + imię", en: "WORECZKI + your name" },
  payRefCopy: "WORECZKI ",
  workshopLanguage: ""      // ← answer for English visitors ("What language is the workshop in?")
};
```

Anything left empty shows a yellow `[do uzupełnienia]` box on the page.

`spotsLeft` updates everything: the counters, the pouches on the clothesline (taken ones turn grey),
the phone sign-up bar, and a red "Zostały tylko X miejsca" badge at 3 or fewer.

## Handy

- Skip the intro while testing: add `#bez-intro` to the address.
- The intro plays once per browser session and opens by itself after ~7 s. It's skipped for people with "reduce motion" turned on.
