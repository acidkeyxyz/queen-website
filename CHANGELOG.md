# Changelog

## Unreleased - 2026-12-24
- Sign-up buttons say "Unirme a la lista de espera" while self-serve signup is closed in the app (they said "Crear cuenta"). Change them back when `SIGNUP_OPEN=true`.
- The Taller and Pro buttons send the plan (`app:signup:TALLER`, `app:signup:PRO`), so the waitlist shows it.
- The yearly charge moved from the feature list to right under the monthly price, with the yearly $890 MXN onboarding fee next to it.
- The closing block of the home no longer says "Crea tu cuenta"; the 3D video description no longer mentions a cursor.

## Unreleased - 2026-12-05
- Privacy notice (LFPDPPP review): names the Departamento de Datos Personales; adds Anthropic, OpenAI and IONOS to the providers; real retention periods (form IP 90 days, unconfirmed signups 90 days, prospects 12 months, bot voice notes 90 days, unpaid balances 72 months); account closing with a 30-day blocking period; ARCO answer deadlines (20 + 15 days); each workshop's own notice shown in the app. Updated date: 5 December 2026.

## 1.1.0 - 2026-10-27
- Hero copy: new eyebrow, headline and paragraph; footer tagline "El ERP de tu taller automotriz".
- Demo video block on the home and the 3D check-in page (WebM/MP4 + poster, pause button, reduced-motion safe).
- Share previews: complete Open Graph/Twitter tags on every page and a generated 1200x630 image per page and function (`public/og/`); the generator fails if text does not fit.
- Production domain set to www.queentires.com.mx; deployed as a DigitalOcean static site from `queen-website-dist`.

## 1.0.0 - 2026-10-27
- First version: home, functions index and nine module pages, pricing, contact, privacy draft, 404.
- Content as Zod-validated JSON; block-based front controller; JSON-LD, sitemap, `llms.txt`, OG image.
- CSS scroll-driven animations (progress bar, hero parallax, reveal, journey line, before/after band, counters) with an IntersectionObserver fallback and reduced-motion support.
- Branding sampled from the YuriApp logo (indigo and gold); icons and OG image generated from the master by `pnpm brand:assets`.
- Footer credit to acidkey.xyz.
