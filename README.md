# Spark Estimator

A mobile-first **repair cost estimator** for the Spark Homes acquisition team. A buyer can
walk a distressed property one-handed and leave knowing three numbers: the **repair total**,
the **maximum offer**, and **whether the deal works**.

Built as a **single self-contained HTML file with zero runtime dependencies** — no Tailwind,
no jQuery, no spreadsheet library. It loads instantly and works **fully offline** as an
installable PWA.

**Live demo:** open `index.html` (see *Run it* below) — or deploy the folder to GitHub Pages.

---

## Why it's built this way

The reference brief allows CDN libraries, but I deliberately shipped **none**. For a tool that
has to work in a basement with no signal, every kilobyte and every network request is a
liability. So the app hand-rolls the two pieces that normally pull in libraries:

- a **ZIP writer** (store method + CRC-32), and
- a minimal **styled XLSX writer** (inline strings, number formats, fills, fonts).

Both were validated against real parsers (`unzip`, `openpyxl`) before shipping. The payoff is a
true offline-first app, an instant cold start, and code that's fully auditable.

## Features (mapped to the brief)

| Requirement | Status |
|---|---|
| Single self-contained HTML + static PWA files | ✅ `index.html`, `sw.js`, `manifest.json`, icons |
| Installable PWA, works offline, localStorage persistence | ✅ cache-first service worker, relative paths |
| Multiple named projects (create / save / switch) | ✅ project drawer, autosave (debounced) |
| 75+ line items, 5 sections, 19 collapsible groups | ✅ generated from `Pricing_List.csv` (108 items) |
| "No action needed" per group | ✅ explicit toggle, counts toward progress |
| Per-project price override **and** global standard-price update | ✅ override > global > catalog default |
| Add / remove line items per item | ✅ custom items + per-item delete |
| **Adjustable rooms** (add/remove instances) | ✅ Bathrooms, Bedrooms, Living, Kitchen are add/remove; Bedroom & Living costs decoupled from Interior/General |
| Per-group progress bar across all rooms | ✅ any checked item *or* "no action" marks a group done |
| Photo capture, thumbnails, removable | ✅ camera/file input, client-side JPEG compression |
| Serial-number parsing from equipment photos | ✅ on-device OCR (lazy-loaded), graceful manual fallback |
| Export ZIP {Excel breakdown + photos}, auto-download | ✅ hand-written ZIP + XLSX |
| Creative addition | ✅ **Deal Analyzer** (see below) |

## Creative addition — Deal Analyzer

The acquisition team's real question is *"what can I pay,"* not *"what do repairs cost."* The
repair total feeds a built-in underwriting view that returns a **Maximum Allowable Offer**
(target-margin rule *or* the 70% rule). Enter a purchase price and it projects profit and
margin and gives a one-glance **Strong / Thin / Pass** verdict — turning a checklist into a
go/no-go instrument the buyer can act on at the curb.

## Architecture

Everything ships in one file. Internally it's organized as:

- **Catalog** — pricing data compiled from `Pricing_List.csv` into a `CATALOG` object (the
  single source of truth for prices, units, and which items prompt for a serial number).
- **Data model** — room types and their groups, runtime `state`, storage keys, and the
  pricing resolution (`project override → global price → catalog default`). Item state is
  namespaced per room instance (`roomId|itemId`), which is what decouples a second bathroom or
  bedroom from the rest of the house.
- **Render** — pure functions that build each view (Estimate, Deal, Photos, Review) from state.
- **Events & export** — delegated event handling, photo capture/compression, OCR, and the
  ZIP/XLSX export engine.

No build step. No bundler. The shipped `index.html` is the source.

## Run it

It's a static site. Any of these work:

```bash
# Python
python3 -m http.server 8000
# then open http://localhost:8000

# or Node
npx serve .
```

> Open it via `http://localhost` (not `file://`) so the service worker registers and you can
> install it / test offline. On a phone, use "Add to Home Screen".

To **deploy**: push this folder to a GitHub repo and enable **Pages**. All asset paths are
relative, so it works from a project subpath (`/your-repo/`) with no config.

## Files

```
index.html                  the app (everything is here)
sw.js                       service worker (offline cache)
manifest.json               PWA manifest
icon-180/192/512*.png       app icons (incl. maskable)
Spark_Estimator_Writeup.pdf one-page project write-up
```

## Tech notes / honest limitations

- **Photos** are stored as compressed JPEGs in `localStorage` — fine for a walkthrough; a
  large archive would warrant IndexedDB.
- **Serial OCR** lazy-loads Tesseract.js from a CDN, so first use needs connectivity; it
  degrades to manual entry offline.
- The ZIP/XLSX writers are purpose-built for this app's output, not general-purpose encoders.

## AI assistance

Built with an AI assistant (Claude) as a pair-programmer — drafting and refactoring modules,
verifying the hand-rolled export engine against real parsers, and tightening the design. All
architecture and product decisions were directed and reviewed by me.
