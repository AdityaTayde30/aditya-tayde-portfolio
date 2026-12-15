# ADITYAGAD – THE LEGACY OF SWARAJYA

An interactive, open-world Maratha-inspired 3D developer portfolio built for **Aditya Tayde** (*Integrated B.Tech CSE | Software Developer | AI/ML Enthusiast*), pairing a third-person 3D hill-fort exploration experience with a fast, accessible **Recruiter Mode (Standard Portfolio)**.

🌐 **Live Website:** https://aditya-tayde-portfolio.vercel.app/  
📄 **Resume PDF:** [Aditya_Tayde_Resume.pdf](https://aditya-tayde-portfolio.vercel.app/resume/Aditya_Tayde_Resume.pdf)

---

## Screenshots

### Title Gate & Minimal Launch Screen
![Adityagad Launch Screen](docs/screenshots/desktop-title-gate.png)

### Desktop 3D Kingdom Gameplay (`Adityagad Courtyard`)
![Adityagad 3D Kingdom Desktop](docs/screenshots/desktop-3d-kingdom.png)

### Recruiter Mode (Conventional Portfolio Navigation)
![Recruiter Mode Portfolio View](docs/screenshots/desktop-recruiter-portfolio.png)

### Mobile Touch Controls (`390x844` Portrait Viewport)
![Mobile 3D Virtual Joystick and Touch Controls](docs/screenshots/mobile-3d-controls.png)

---

## Project Overview & 3D Concept

Rather than presenting only a static scrolling page, **Adityagad** reimagines the portfolio as a walkable Sahyadri-inspired hill fort where each architectural hall represents a real section of Aditya Tayde's developer profile:

- **Fictional Player Avatar:** An original third-person Maratha warrior with customizable *Pheta* turban/drape colors, *Angarkha* tunic shades, cuirass finish (`steel`, `brass`, `iron`), flowing sash/cloak, and ceremonial *Dhal* shield.
- **Open-World Citadel & Outer Village:**
  1. **Rajmahal • Adityagad** — Main Kingdom & Personal Introduction
  2. **Dastavej Mahal** — Interactive Resume Viewer, Download & Print + **Document Vault** (`Personal & Government Documents`, `Education & Academic Certificates`, `Achievements & Participation Certificates`)
  3. **Yoddha Maidan** — Technical Skills & Core CS Foundations
  4. **Ranniti Sabha** — Featured Engineering Projects (`Shetkari Raja`, `AI Chat Assistant`, `Student Management System`, `Portfolio Engine`)
  5. **Vidya Mandir** — Education Journey
  6. **Vijay Kaksha** — Certifications & Achievements (`15 LinkedIn Learning Courses`, `4 Credly Badges`, `3 Kaggle Badges`, Workshops & Hackathons)
  7. **Google Cloud Hall** — `16 Google Cloud Skills Boost Badges` (Diamond League, 6,138 pts) & `8 Google Builders Hub Badges`
  8. **Council Hall** — Leadership & Campus Campaigns
  9. **Innovation Lab** — AI Automation & `PATIL AI` (`n8n` Workflow)
  10. **Research Hall** — Verified Scholarly Proposal & Actual Publication Status
  11. **Nazar Buruj** — Direct Contact, Form Validation & Verified Social/Developer Profiles
  12. **Shantivan** — Outer Garden, Sanctuary Pond, Knowledge Scrolls Codex & Royal Notice Board
  13. **Maha Dwar** — Hinged double teak/iron entrance gates leading across the moat bridge (`Setu`) into **Peth Village**, animated villagers & patrol guards, horses, a rolling bullock cart, and the hidden **Gupt Bhuyar** passage behind the east wall.

Visitors who prefer direct browsing can click **Options -> Normal Portfolio (Recruiter Mode)** at launch or **Recruiter Mode** in the top HUD at any time.

---

## Technology Stack

Verified directly from [package.json](package.json):

| Layer | Technology |
| :--- | :--- |
| **UI Framework** | React 18 (`react`, `react-dom`) + TypeScript (`5.6`) |
| **Build Tooling** | Vite 6 (`@vitejs/plugin-react`) |
| **3D Rendering Engine** | Three.js (`three`), React Three Fiber (`@react-three/fiber`), `@react-three/drei` |
| **Styling & Motion** | Tailwind CSS (`tailwindcss`), PostCSS, Framer Motion (`framer-motion`) |
| **Icons & Audio** | Lucide React (`lucide-react`), procedural Web Audio API soundscape (`src/audio/soundscape.ts`) |
| **Deployment & Hosting** | Vercel (`vercel.json` static SPA routing) synced with GitHub (`main` branch) |

*(Note: This project is built as a client-side React + Vite SPA, not Next.js.)*

---

## Installation & Local Development

### Prerequisites
- **Node.js** `18+` (recommended `20.x` or `22.x`)
- **npm** `9+`

### Steps
```bash
# 1. Clone the repository
git clone https://github.com/AdityaTayde30/aditya-tayde-portfolio.git
cd aditya-tayde-portfolio

# 2. Install dependencies
npm install

# 3. Start local Vite development server
npm run dev
```
Open `http://localhost:5173/` in your browser.

### Production Build & Preview
```bash
# Type-check with TypeScript and build optimized dist/ assets
npm run build

# Preview the production bundle locally
npm run preview
```

---

## Project Structure & Architecture

```text
aditya-tayde-portfolio/
├── index.html                        # Root HTML entry, Google verification tag, SEO metadata, JSON-LD & <noscript> fallback
├── package.json                      # Dependencies & Vite scripts
├── vercel.json                       # SPA rewrite rules for Vercel deployment
├── docs/
│   └── screenshots/                  # Verified Desktop & Mobile screenshots
├── public/
│   ├── robots.txt                    # Search engine crawl directives & sitemap reference
│   ├── sitemap.xml                   # XML sitemap for homepage & resume PDF
│   ├── badges/                       # Google Cloud Skills Boost, Google Builders Hub & Credly badge images
│   ├── certificates/                 # LinkedIn Learning (15 PDF renders), Kaggle (3), Hackathons & Workshops
│   ├── documents/                    # Verified document archive scans (Personal, Academic, Achievements)
│   └── resume/
│       └── Aditya_Tayde_Resume.pdf   # Original downloadable resume PDF
└── src/
    ├── App.tsx                       # App state controller, progressive loader, localStorage persistence, audio/HUD wiring
    ├── main.tsx                      # React entry point
    ├── index.css                     # Tailwind layers, typography & mobile scroll-lock utilities
    ├── audio/
    │   └── soundscape.ts             # Optional Web Audio API ambient soundtrack & interaction chimes
    ├── components/
    │   ├── ClassicPortfolioView.tsx  # Recruiter Mode responsive layout & navigation
    │   ├── GameHud.tsx               # Live SVG Mini-Map, Journey/Scroll progress, Help modal, Time/Weather triggers
    │   ├── LoadingScreen.tsx         # Minimal Start / Options gate + WebGL unavailability fallback
    │   ├── MobileControls.tsx        # Multi-touch virtual joystick & Walk/Run/Jump/Interact controls
    │   ├── PauseMenu.tsx             # Graphics quality (Low/Med/High), Sound, Touch mode, Day/Night & Weather settings
    │   ├── PortfolioDrawer.tsx       # In-game modal wrapper for interacting with 3D buildings
    │   ├── PortfolioSections.tsx     # Data-driven views for all 13 portfolio sections + document/cert lightboxes
    │   ├── WorldFeaturesModals.tsx   # Yoddha Warrior Customizer & Royal Notice Board (Rajpatra)
    │   └── WorldMapModal.tsx         # Interactive Kingdom World Map & Fast Travel (Walk Here / Open Hall)
    ├── data/
    │   └── portfolio.ts              # Typed source-verified portfolio, badge, certificate, project & lore data
    └── three/
        ├── fortPhysics.ts            # AABB wall/tower colliders, staircases, moat bridge & hidden chamber geometry
        ├── LivingWorld.tsx           # Patrol guards, Peth villagers, horses, bullock cart, rain, notice board & scrolls
        ├── MarathaFortScene.tsx      # 3D Canvas, Sky/Stars, paired PBR materials, Sahyadri plateau & third-person camera
        ├── MarathaWarrior.tsx        # Articulated third-person customizable Maratha warrior character
        └── textures.ts               # Procedural canvas PBR diffuse, bump, roughness & woven-cloth textures
```

---

## Gameplay Controls & Portfolio Navigation

### Desktop Controls
| Input | Action |
| :--- | :--- |
| `W` `A` `S` `D` / `Arrow Keys` | Move character around Adityagad & Peth Village |
| `Shift` | Sprint |
| `Space` | Jump (stairs, causeway, bridge & courtyard) |
| `Click & Drag` | Orbit third-person camera freely around the warrior |
| `Mouse Wheel` | Zoom camera in / out (with wall collision clamping) |
| `E` | Open portfolio hall when standing inside an interaction ring |
| `ESC` | Open Settings / Pause Menu or close open modals |

### Mobile & Tablet Controls (Portrait & Landscape)
- **Virtual Joystick (Bottom-Left):** Multi-touch steering pad (`changedTouches` tracked by identifier).
- **Camera Swipe (Right Half of Screen):** Swipe freely on the right side while walking simultaneously with the left thumb.
- **Action Buttons (Bottom-Right):** Dedicated **Walk/Run**, **Jump**, and contextual **Interact** buttons.
- **Scroll Protection:** Uses `touch-action: none` and `overscroll-behavior: none` on `.game-surface` to prevent accidental page scrolling during gameplay.

### Conventional Navigation
- Click **Options -> Normal Portfolio (Recruiter Mode)** on the title gate or **Recruiter Mode** from the top HUD bar to jump immediately to a clean, conventional web portfolio with sticky header navigation.

---

## Google SEO & Search Console Implementation

Configured inside [index.html](index.html), [public/sitemap.xml](public/sitemap.xml), and [public/robots.txt](public/robots.txt):
- **Ownership Verification:** Includes `<meta name="google-site-verification" content="s4opOr8Ap_ju52TXsYS0yvtX5vQGAJIFPZR9Wl5oc3E" />` in `<head>` (no duplicates).
- **Canonical URL & Meta Tags:** Canonical link (`https://aditya-tayde-portfolio.vercel.app/`), descriptive `<title>`, `<meta name="description">`, `<meta name="robots" content="index, follow" />`, Open Graph, and Twitter Card metadata.
- **Structured Data:** `schema.org/Person` JSON-LD block describing Aditya Tayde's headline, location (`Maharashtra, India`), verified skills, contact info, and external developer profile `sameAs` links.
- **Crawl Accessibility:** Sitemap (`sitemap.xml`), `robots.txt` pointing cleanly to the live sitemap, plus semantic `<noscript>` portfolio summary & verified links.

---

## Verified Features, Limitations & Future Improvements

### Verified Working Features
- Playable 3D fortress & outer village with collision physics, camera occlusion raycasting, third-person animations, and fast travel via World Map / live SVG Mini-Map.
- Dynamic Time-of-Day (`Sunrise`, `Noon`, `Sunset`, `Night` with stars, `Auto` solar arc) and Weather (`Clear`, `Rain`, `Fog`).
- Persistent local progress (`localStorage`: explored halls, collected Knowledge Scrolls, graphics quality, touch mode, and warrior customization).
- Graphics quality scaler (`Low`, `Medium`, `High`) tuning DPR, shadow resolution, and particle density for mobile & desktop devices, plus automatic WebGL fallback to Recruiter Mode.
- Verified real credentials: `16 Google Cloud Skills Boost` badges, `8 Google Builders Hub` badges, `4 Credly` badges, `3 Kaggle` badges, `15 LinkedIn Learning` certificates, Hackathons, Resume PDF preview/download, and `3-section Document Vault`.

### Current Limitations
- **Client-Side Rendering (SPA):** Because Vite builds a client-side React SPA without server-side pre-rendering, full interactive DOM content hydrates in JavaScript (mitigated for crawlers via JSON-LD, meta tags, `sitemap.xml`, `robots.txt`, and `<noscript>` content).
- **Contact Form Dispatch:** Contact form performs client-side validation and opens a pre-filled `mailto:` dispatch rather than submitting through a server-side email API.
- **Browser Local Storage:** Saved exploration progress and character customization stay local to the visitor's browser.

### Future Improvements
- Add optional static pre-rendering (`vite-ssg` / SSR) for instant HTML indexing of every project and credential card.
- Connect the Contact form to a serverless email endpoint (e.g., Resend or Vercel Functions) alongside the `mailto:` fallback.
- Support keyboard accessibility shortcuts directly inside the 3D World Map and customizable camera sensitivity sliders in Settings.

---

## GitHub Repository Topics

Recommended topics for this repository (`Next.js` intentionally excluded as Vite + React is used):
`personal-portfolio` `threejs` `react` `typescript` `3d-portfolio` `web-development` `google-search-console`
