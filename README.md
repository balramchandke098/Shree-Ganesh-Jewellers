# Shree Ganesh Jewellers — Premium Business Website

A single-page premium website for **Shree Ganesh Jewellers**, Bazar Chowk, Barud, Madhya Pradesh 451440 — royal burgundy & antique-gold aesthetic, product catalogue with category filters, photo gallery with lightbox, Google reviews block, and a click-to-call / directions / enquiry conversion flow.

**Stack:** Vite · React 19 · TypeScript · Tailwind CSS v4 · Lucide icons

---

## Quick start

```bash
npm install
npm run dev        # local preview at http://localhost:5173
npm run build      # production build → dist/
npm run preview    # serve the production build locally
```

## Deploy

The build output is fully static with **relative asset paths** — it works on any host:

| Host | Command | Output |
|---|---|---|
| Netlify | Build: `npm run build` | Publish dir: `dist` |
| Vercel | Framework: Vite | Output: `dist` |
| GitHub Pages | `npm run build` then publish `dist` | Set base path if using a project sub-path |
| Any shared hosting | `npm run build` and upload `dist/` contents | — |

After going live on a domain, set `siteUrl` in `src/config/site.config.ts` **and** add `<link rel="canonical">` + `og:url` to `index.html` (marked with a comment).

---

## Editing business information (for the owner / maintainer)

**Everything editable lives in one file: `src/config/site.config.ts`.**

| What | Where |
|---|---|
| Phone number | `phone`, `phoneDisplay` |
| Address | `addressLine1`, `addressLine2`, `mapsQuery` (drives directions + map) |
| Business hours | `hours` array — currently only "Closes 8:00 PM" is set |
| Google rating / reviews | `rating`, `reviewCount` |
| Google reviews button | set `googleProfileUrl` to the verified profile URL → button appears |
| GSTIN | `gstin` + set `showGstin: true` only after owner confirmation |
| Social icons | add `instagram` / `facebook` / `youtube` URLs to `socials` → icons appear |
| About text | `aboutHeading`, `aboutParagraphs` |
| Why Choose Us cards | `whyChooseUs` array |
| Enquiry form backend | set `formEndpoint` (e.g. a Formspree URL) → submit button activates; while empty the form honestly shows *"Form connection pending — please call us"* |
| Promo video | set `videoUrl` → video section appears under "Why Choose Us" |
| Site domain | `siteUrl` (also add canonical/OG URL in `index.html`) |

### Adding a product / photo

1. Drop the photo into `public/images/`.
2. Add an entry in `src/data/products.ts`:

```ts
{
  id: "unique-id",
  name: "Design name",
  category: "Traditional Earrings", // one of the 5 categories in src/types.ts
  image: "images/your-photo.jpg",
  note: "Honest caption of what the photo shows",
}
```

> **Rule:** never add prices, purity/carat or availability — pricing is always *on enquiry*.
> Weight is only added via `weightRange` when confirmed or visible on the photograph.

### Categories

The five fixed categories live in `src/types.ts` (`CATEGORIES`):
Traditional Earrings · Designer Earrings · Gold Rings · Traditional Jewellery · Latest Designs.
Categories with no products show an honest *"New designs in store — call to enquire"* state.

---

## Project structure

```
├── public/
│   ├── images/            # store photographs (owner's own)
│   └── favicon.svg
├── src/
│   ├── config/site.config.ts   # ← all editable business data
│   ├── data/products.ts        # product catalogue
│   ├── types.ts                # types + category list
│   ├── components/             # Navbar, Hero, Collection, FeaturedGallery,
│   │                           # Lightbox, About, WhyChooseUs, Reviews,
│   │                           # Contact, EnquiryForm, Footer, FloatingCTA, …
│   ├── App.tsx                 # section composition + enquiry prefill
│   ├── main.tsx
│   └── index.css               # Tailwind v4 theme tokens
├── docs/superpowers/       # design spec + implementation plan
├── index.html              # SEO meta + LocalBusiness (JewelryStore) JSON-LD
└── vite.config.ts
```

## Features

- Sticky navigation (transparent → burgundy on scroll), premium mobile menu
- Mobile bottom **Call / Directions** bar; desktop floating **Enquire** CTA
- Collection with 5 category filters, product cards, per-product *Enquire Now* (prefills the contact form)
- Featured gallery with lightbox (arrow keys, Esc, scroll lock)
- Scroll-reveal animations that respect `prefers-reduced-motion`
- Validated enquiry form with real loading / success / error states — **no fake submissions**
- Click-to-call, Google Maps directions, map embed, editable hours
- SEO: titles, description, Open Graph, `JewelryStore` JSON-LD (verified fields only), lazy-loaded images, semantic HTML, skip link, visible focus rings

## Known pending items (owner inputs)

1. Photo with the "1.300 gm To 3.00 gm" weight caption was not supplied — add it to `public/images/` when available.
2. Google Business Profile URL → enables the *View Google Reviews* button.
3. Form endpoint URL → enables live form submission.
4. GSTIN confirmation → set `showGstin: true`.
5. Promo video → set `videoUrl`.
6. Full weekly business hours → extend the `hours` array (and optionally JSON-LD `openingHours`).
