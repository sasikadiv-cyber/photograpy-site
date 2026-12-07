# Photography — an editorial folio

A portfolio site for a photographer. Editorial typography, full-bleed imagery,
and motion that stays out of the photograph's way.

<br />

<img src="./docs/preview-hero.jpg" alt="Photography — hero" width="100%" />
<img src="./docs/preview-works.jpg" alt="Photography — selected works" width="100%" />

<br />

## What's inside

- **Hero** — oversized name, a single line of intent, and a slow cinematic reveal
- **Selected works** — a responsive gallery with a full-screen lightbox
- **Booking** — a shoot enquiry form with date, type and location fields
- **Pages** — Home, Works, Services, About, Contact, routed client-side
- **Motion** — Lenis smooth scroll, reveal-on-scroll, a hover cursor, a preloader
- **Aesthetic** — near-black, hairline type, one accent; the photographs are the colour

## Stack

| Layer | Choice |
| :-- | :-- |
| Framework | React + TypeScript |
| Routing | React Router (`HashRouter`) |
| Build | Vite 7 |
| Styling | Tailwind CSS 4 |
| Motion | Framer Motion + Lenis |
| Icons | Lucide |

## Running it locally

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build → dist/
npm run preview  # preview the build
```

## Structure

```
src/
├─ components/     # Navbar, Hero, Works, Lightbox, BookingModal, Cursor, …
├─ pages/          # Home, AboutPage, ServicesPage, ContactPage
├─ data/photos.ts  # every photograph and caption
└─ index.css       # tokens + motion primitives
```

Photographs and captions live in `src/data/photos.ts` — swap the array and the
whole gallery, lightbox and captions follow.

## Status

A hobby build, made to learn a full editorial front-end. The photographer,
the photographs and the copy are placeholders for the design.

---

<sub>Built by [Sasika Randunuge](https://github.com/sasikadiv-cyber) · Kandy, Sri Lanka</sub>
