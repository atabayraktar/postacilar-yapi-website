# Postacılar Yapı

Website for Postacılar Yapı, a construction company in Çanakkale, Turkey, showing its residential projects for sale. I first built it in 2021 and have kept it updated since.

**Live:** https://postacilaryapi.com

## What's in it

- A detail page for every project: Life, Life 2, Prestige, Nova, Yakamoz, İdil, Nilüfer and Lotus
- Photo galleries with zoom and project details
- Interactive map of the project areas
- Animated project and unit counters, scroll animations
- Sticky contact buttons and a contact form
- Turkish and English
- SEO: meta tags and Open Graph for each project page

## Tech stack

| | |
|---|---|
| Framework | Next.js 11 (Pages Router), React 17 |
| Styling | Sass (SCSS), React Bootstrap |
| Map | Leaflet |
| Sliders | Swiper |
| Hosting | Firebase Hosting (static export) |

## Running it

```bash
npm install
npm run dev      # http://localhost:3000
npm run export   # static output: _static/
firebase deploy
```

Pages live in `pages/`, components in `components/`, translations in `public/locales/`.
