<div align="center">

# Hikayat Suq — Old City Stories

**Every door in the Old City has a story.**

A bilingual Progressive Web App connecting visitors with the shops, workshops, and landmarks of Jerusalem's Old City.

*Developed for the ITIQ Hackathon, December 4, 2026.*

</div>

---

## Overview

Hikayat Suq is a bilingual (Arabic and English, RTL/LTR) Progressive Web App that brings the human and historical stories of Jerusalem's Old City shops, workshops, and landmarks to life. A QR plaque mounted on each door gives visitors instant access to that location's story, turning a walk through the alleys into an interactive storytelling experience that drives foot traffic and sales to local artisans. The application is designed offline-first so it stays usable where mobile reception is weak.

This project was built for the **ITIQ Hackathon on December 4, 2026**.

## Problem Statement

- Visitors routinely walk past multi-generational workshops and family-run shops without any knowledge of their heritage or history.
- Shop owners lack accessible digital tools to tell their stories and promote their businesses.
- The narrow stone alleys of the Old City have unreliable cellular connectivity, limiting the usefulness of conventional web applications.

## Solution

Hikayat Suq assigns every shop and landmark a door-mounted QR code that opens its story in both languages, in text and audio. The platform combines this with:

- A grounded AI guide that answers visitor questions using only verified place information.
- A walking trail planner that always includes local businesses along the route.
- A points-and-rewards passport that encourages exploration and local purchasing.

## Key Features

### 1. Bilingual Place Stories with Audio (`/place/:id`)
- Stories available in Arabic and English, with a per-story language toggle.
- Plays recorded owner audio when available; otherwise falls back to built-in Text-to-Speech (Web Speech API) in the story's language.
- Photo album with lightbox viewer and an embedded mini-map with Google Maps walking directions.

### 2. QR Scanner and Printable Door Plaques (`/scan`, `/owner/qr`)
- In-browser camera QR scanning using `jsQR`, throttled to conserve battery.
- Demo scan mode for presentations without a camera.
- Print-ready, arch-styled QR cards for every shop and landmark.

### 3. Hybrid AI and Geographic Trail Planner (`/trail`)
- Configurable inputs: starting point (Damascus Gate, Jaffa Gate, any location, or live GPS), duration (1–4 hours), interests (History, Holy Sites, Food and Sweets, Crafts), a family-friendly option, and an unvisited-places-only filter.
- **Hybrid route engine:** AI selects relevant stops and guarantees the inclusion of local shops; `src/lib/trailGeo.js` then optimizes stop order using Haversine distance, Nearest-Neighbor, and 2-Opt to eliminate backtracking.
- Leg-by-leg walking time and distance, progress tracking, stop removal, and one-click export of the full route to Google Maps.

### 4. Interactive Offline-Capable Map (`/map`)
- Street map built with Leaflet and OpenStreetMap, rendering pedestrian routes through actual alleyways via the OSM `routed-foot` service.
- An Old City walls polygon geofence keeps all routes strictly inside the walls.
- Automatic (and manual) fallback to a hand-drawn SVG map when no connection is available.

### 5. Grounded AI Guide (`GuideChat`)
- Multi-turn Q&A assistant with six-turn conversational memory.
- Answers are restricted to the place's verified story and facts to prevent fabricated information.
- Supports Google Gemini and OpenAI, with graceful offline and demo-mode handling.

### 6. Story Passport, Points, and Offers (`/passport`)
- Automatic passport stamps and points: +10 points per discovered story and +30 points per shopkeeper-confirmed purchase, with a 24-hour cooldown to prevent abuse.
- Points redeemable for unique, single-use voucher codes (`CODE-XXXX`), which shopkeepers can mark as used.
- Dedicated "My Coupons" section and a discovery progress bar.

### 7. Shop Owner Panel and AI Story Builder (`/owner`, `/owner/story`)
- Three-step onboarding wizard for shop owners:
  1. Record or upload a voice narration, with live Arabic speech-to-text in Chrome and Edge.
  2. Upload shop photos.
  3. Select an Old City quarter or provide GPS coordinates.
- AI composes the story and translates it into both languages, ready to publish with a printable QR code.

### 8. Offline-First PWA
- Installable on mobile devices.
- Service Worker (`public/sw.js`) with a "Save for offline use" option that caches stories and images before visitors enter the alleys.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 8, React Router 7, custom CSS design system (RTL/LTR) |
| Maps and Routing | Leaflet, OpenStreetMap, OSM `routed-foot` pedestrian routing, Haversine and 2-Opt optimization |
| QR and Media | `jsqr`, `qrcode.react`, Web Speech API (SpeechRecognition and SpeechSynthesis), MediaRecorder |
| AI and Backend | Vercel Serverless Function (`api/ai.js`), Google Gemini (`gemini-2.5-flash`) or OpenAI (`gpt-4o-mini`) in JSON mode |
| Offline and Storage | PWA Manifest, Service Worker (`public/sw.js`), `localStorage` |

## Getting Started

### Prerequisites

- Node.js 18 or later

### Installation

```bash
git clone https://github.com/Mohammad-Othman-del/HACKATHON_2026.git
cd HACKATHON_2026
npm install
npm run dev
```

The application will be available at **http://localhost:5173**.

> **Note for Windows users:** If PowerShell blocks execution of `npm.ps1`, use `npm.cmd install` and `npm.cmd run dev` instead.

### Enabling Live AI (Optional)

The application is fully functional without an API key, using built-in offline trails and demo responses. To enable live AI features:

1. Copy `.env.example` to `.env`.
2. Add one of the following provider keys:
   ```env
   GEMINI_API_KEY=your_gemini_key_here
   # or
   OPENAI_API_KEY=your_openai_key_here
   ```
3. Restart the development server with `npm run dev`.

### Testing the Production Build and Offline Mode

The Service Worker is only active in production builds:

```bash
npm run build
npm run preview
```

## Deployment

The project is configured for deployment on Vercel:

1. Push the repository to GitHub on the `main` branch.
2. In the Vercel dashboard, select **New Project** and import the repository.
3. Add `GEMINI_API_KEY` or `OPENAI_API_KEY` under **Settings → Environment Variables**.
4. After deployment, open `/owner/qr` on the live URL to print the QR door plaques.

## Project Structure

| Path | Description |
| --- | --- |
| `src/pages/` | Application routes: `Home`, `Place`, `MapPage`, `TrailPlanner`, `Passport`, `Scan`, `Owner`, `StoryBuilder`, `QrCodes` |
| `src/components/` | Reusable UI components: `RealMap`, `PlaceMap`, `PlaceMedia`, `PlaceImage`, `GuideChat`, `ShopOffers`, `Icon` |
| `src/lib/trailGeo.js` | Geo-routing engine: Haversine distance, Nearest-Neighbor and 2-Opt optimization, OSM foot routing, Old City geofence, Google Maps URL generation |
| `src/data/places.json` | Curated Old City shops and landmarks with bilingual stories, coordinates, and offers |
| `src/store.js` | Local state management: passport stamps, points and cooldowns, voucher generation, media, and the `/api/ai` client |
| `src/i18n.jsx` | Complete Arabic and English UI dictionary with RTL/LTR provider |
| `src/index.css` | Design tokens inspired by Jerusalem stone, wood, and gold leaf, plus responsive layout |
| `api/` | Serverless AI endpoint (`api/ai.js`, `api/_ai-core.js`) with input validation and native JSON mode |
| `public/` | Place images, SVG app icon, `manifest.webmanifest`, and the offline Service Worker `sw.js` |

## Notes

- Place coordinates in `src/data/places.json` are approximate.
- Demo shops (identified by the `demo-*` prefix) accept the purchase code `2026` for testing the loyalty and rewards flow.

## Acknowledgments

Developed for the **ITIQ Hackathon, held on December 4, 2026**.
