# ADITYAGAD – THE LEGACY OF SWARAJYA

> Interactive open-world 3D developer portfolio built with **React**, **TypeScript**, **Vite**, **Three.js**, and **Tailwind CSS** — pairing a playable Sahyadri hill-fort experience with a fast **Recruiter Mode** conventional portfolio.

🌐 **Live Portfolio:** https://aditya-tayde-portfolio.vercel.app/  
📄 **Resume PDF:** [Download Resume (PDF)](https://aditya-tayde-portfolio.vercel.app/resume/Aditya_Tayde_Resume.pdf)  
💻 **Repository:** https://github.com/AdityaTayde30/aditya-tayde-portfolio

> **Recommended GitHub Repository Description:**  
> `Interactive open-world Maratha-inspired 3D developer portfolio (Adityagad) with third-person exploration, mobile touch controls, and a conventional Recruiter Mode — built with React, TypeScript, Vite & Three.js.`

---

## Recruiter Quick Overview

| Highlights (Source-Verified) | Summary |
| :--- | :--- |
| **Candidate** | **Aditya Tayde** — Integrated B.Tech CSE \| Software Developer \| AI/ML Enthusiast (Maharashtra, India) |
| **Two Viewing Modes** | **3D Kingdom Mode** (walkable third-person citadel) & **Recruiter Mode** (conventional portfolio) |
| **Interactive World Locations** | **13 Hall Locations** + interactive **Maha Dwar** entrance gates & **Gupt Bhuyar** hidden passage |
| **Featured Projects** | *Shetkari Raja*, *AI Chat Assistant*, *Student Management System*, *Portfolio Website and Interactive Engine* |
| **Credentials & Documents** | **36 Certificates** (`15 LinkedIn Learning`), **16 Google Cloud Skills Boost** badges, **8 Google Builders Hub** badges, **4 Credly** badges, **3 Kaggle** badges, **18 Document Vault** scans, **10 Social/Developer Profiles** |

---

## Live Demo & Screenshots

### Title Gate (`Start` & `Options` Launcher)
![Adityagad Launch Screen](docs/screenshots/desktop-title-gate.png)

### Desktop 3D Open World (`Rajmahal • Adityagad Courtyard`)
![Adityagad 3D Kingdom Desktop](docs/screenshots/desktop-3d-kingdom.png)

### Recruiter Mode (Conventional Portfolio Navigation)
![Recruiter Mode Portfolio View](docs/screenshots/desktop-recruiter-portfolio.png)

### Mobile Portrait 3D Gameplay (`390x844` Touch Controls)
![Mobile 3D Virtual Joystick and Touch Controls](docs/screenshots/mobile-3d-controls.png)

---

## Portfolio World & Architecture

### 1. Kingdom Locations Mapped to Portfolio Content (`src/data/portfolio.ts`)
1. **Rajmahal • Adityagad** (`home`) — Royal Citadel & Personal Introduction
2. **Dastavej Mahal** (`resume`) — Interactive Resume Preview, Download PDF & Print
3. **Document Vault** (`documents`) — 3-section official scan archive (`Personal & Government Documents`, `Education & Academic Certificates`, `Achievements & Participation Certificates`)
4. **Yoddha Maidan** (`skills`) — Programming, Web, Database, Linux, Tools, AI/ML & Soft Skills
5. **Ranniti Sabha** (`projects`) — Featured Software & Mobile Builds
6. **Vidya Mandir** (`education`) — Academic Journey & Grades
7. **Vijay Kaksha** (`certificates`) — Certificates, Kaggle Badges, Credly Digital Credentials, Hackathons & Workshops
8. **Google Cloud Hall** (`google-badges`) — 16 Google Cloud Skills Boost Badges (Diamond League • 6,138 pts) & 8 Google Builders Hub Badges
9. **Council Hall** (`leadership`) — Promotional Campaigns, Technical Events & Teamwork
10. **Innovation Lab** (`innovation`) — `PATIL AI` (`n8n` workflow) & Applied AI/ML Experiments
11. **Research Hall** (`research`) — Verified Editorial Chapter Proposal & Publication Status
12. **Nazar Buruj** (`contact`) — Direct Contact Actions, Form Validation & All Verified Profiles
13. **Shantivan** (`shantivan`) — Outer Sanctuary Garden, **Collectible Knowledge Scrolls (`6`)** & **Royal Notice Board (`4`)**

### 2. High-Level System Architecture

```text
+-------------------------------------------------------------------+
|                         src/App.tsx                               |
|   State Controller • Progressive Loader • LocalStorage Persistence |
|   WebGL Check • Mode Switch (Title Gate / 3D World / Recruiter)   |
+----------------+----------------------------------+---------------+
                 |                                  |
                 v                                  v
+----------------------------------+   +----------------------------+
|   3D Game Layer (Lazy Loaded)    |   |   Portfolio & UI Overlay   |
|----------------------------------|   |----------------------------|
| src/three/MarathaFortScene.tsx   |   | src/components/            |
|  • React Three Fiber <Canvas>    |   |  • GameHud (Mini-Map/Help) |
|  • Sky, Stars, Fog & Rain        |   |  • MobileControls          |
|  • Raycasted 3rd-Person Camera   |   |  • PauseMenu (Settings)    |
|                                  |   |  • WorldMapModal           |
| src/three/fortPhysics.ts         |   |  • WorldFeaturesModals     |
|  • AABB walls, stairs & bridge   |   |  • PortfolioDrawer         |
|  • Working Maha Dwar gate bounds |   |  • ClassicPortfolioView    |
|  • Hidden Gupt Bhuyar gap        |   |  • PortfolioSections       |
|                                  |   +-------------+--------------+
| src/three/MarathaWarrior.tsx     |                 |
|  • Animated articulated character |                 v
|  • Customizable Pheta/Armor/Shield|  +----------------------------+
|                                  |   | src/data/portfolio.ts      |
| src/three/LivingWorld.tsx        |   | Single source of truth for |
|  • NPCs, Horses, Bullock Cart    |   | locations, resume, badges, |
|  • Scrolls & Notice Board        |   | docs, scrolls & notices    |
|                                  |   +----------------------------+
| src/three/textures.ts            |
|  • Procedural PBR canvas maps    |
+----------------------------------+
```

- **Performance Engineering:** Movement, gravity, stair ramps, camera occlusion raycasting, and character limb animation run inside `useFrame` using mutable refs to avoid React re-renders at 60 FPS. The heavy 3D scene chunk (`Three.js` + `@react-three/fiber`) is lazy-loaded via `React.lazy` in [src/App.tsx](src/App.tsx).
- **Procedural PBR Assets:** [src/three/textures.ts](src/three/textures.ts) synthesizes paired diffuse (`map`), height (`bumpMap`), and surface `roughnessMap` textures (with `anisotropy = 8`) plus woven cloth maps at startup without external 3D texture packs.

### 3. Project Directory Structure

```text
aditya-tayde-portfolio/
├── index.html                        # Entry HTML, Google verification tag, SEO metadata, JSON-LD & <noscript>
├── package.json                      # Vite scripts & dependency manifest
├── vercel.json                       # Static SPA rewrite rule
├── LICENSE                           # MIT License (Copyright (c) 2026 AdityaTayde30)
├── docs/screenshots/                 # Verified Desktop & Mobile PNG screenshots
├── public/
│   ├── robots.txt                    # Crawl permissions & sitemap directive
│   ├── sitemap.xml                   # XML sitemap (homepage & resume PDF)
│   ├── badges/                       # Google Cloud, Google Builders Hub & Credly badges
│   ├── certificates/                 # LinkedIn Learning (15 PDFs), Kaggle (3), Hackathons & Workshops
│   ├── documents/                    # Verified 3-section Document Vault image scans
│   └── resume/Aditya_Tayde_Resume.pdf
└── src/
    ├── App.tsx
    ├── main.tsx
    ├── index.css
    ├── audio/soundscape.ts
    ├── components/
    ├── data/portfolio.ts
    └── three/
```

---

## Technology Stack

Verified directly against [package.json](package.json):

- **Frontend:** React 18 (`react`, `react-dom`), TypeScript `5.6`
- **Build Tool:** Vite 6 (`@vitejs/plugin-react`)
- **3D Engine & Scene Graph:** Three.js (`three`), `@react-three/fiber`, `@react-three/drei`
- **Styling & Animation:** Tailwind CSS, PostCSS, Framer Motion (`framer-motion`), Lucide Icons (`lucide-react`)
- **Audio:** Procedural Web Audio API (`src/audio/soundscape.ts`)
- **Hosting:** Vercel static SPA deployment

*(Explicit note: This project uses React, TypeScript, Vite, and Three.js — **not** Next.js.)*

---

## Gameplay Controls & Navigation

| Mode | Action | Control |
| :--- | :--- | :--- |
| **Desktop 3D** | Move / Sprint / Jump | `WASD` or `Arrow Keys` / `Shift` / `Space` |
| **Desktop 3D** | Rotate / Zoom Camera | `Click & Drag` / `Mouse Wheel` |
| **Desktop 3D** | Open Hall / Settings | `E` (inside glowing ring) / `ESC` |
| **Mobile & Tablet** | Move (Portrait & Landscape) | Bottom-left virtual joystick |
| **Mobile & Tablet** | Look Around | Swipe anywhere on right side of screen |
| **Mobile & Tablet** | Sprint / Jump / Open Hall | `Walk/Run`, `Jump` & contextual `Interact` buttons |
| **Fast Travel** | Jump to any Building | Click live **Mini-Map** or **World Map** -> `Walk Here` / `Open Hall` |
| **Conventional Web** | Bypass 3D World | **Options -> Normal Portfolio (Recruiter Mode)** or HUD **Recruiter Mode** |

---

## Setup, Installation & Deployment

### Local Development
```bash
git clone https://github.com/AdityaTayde30/aditya-tayde-portfolio.git
cd aditya-tayde-portfolio
npm install
npm run dev
```
Visit `http://localhost:5173/`.

### Build & Local Production Preview
```bash
npm run build
npm run preview
```

### Vercel Deployment
This repository is connected directly to Vercel via [vercel.json](vercel.json) (`vite` framework preset):
1. Push commits to the `main` branch (`git push origin main`).
2. Vercel automatically runs `npm run build` (`tsc && vite build`), outputs `dist/`, serves static files (`sitemap.xml`, `robots.txt`, PDFs, assets), and falls back to `/index.html` for SPA routes.
3. For manual CLI deployment:
   ```bash
   npx vercel --prod
   ```

---

## Google SEO & Search Console Setup

Implemented in [index.html](index.html), [public/sitemap.xml](public/sitemap.xml), and [public/robots.txt](public/robots.txt):
- **Ownership Verification Tag:** `<meta name="google-site-verification" content="s4opOr8Ap_ju52TXsYS0yvtX5vQGAJIFPZR9Wl5oc3E" />` in `<head>` (verified single occurrence).
- **Metadata & Canonical:** `<link rel="canonical" href="https://aditya-tayde-portfolio.vercel.app/" />`, descriptive SEO `<title>`, `<meta name="description">`, `<meta name="robots" content="index, follow" />`, Open Graph, and Twitter tags.
- **Structured Data:** Valid `schema.org/Person` JSON-LD with verified skills (`knowsAbout`), contact info, and external developer profile `sameAs` URLs.
- **Crawler Discovery:** `sitemap.xml` and `robots.txt` served at root with `HTTP 200`, plus `<noscript>` portfolio summary links.

---

## Verified Features, Limitations & Future Improvements

### Verified Working Features
- Third-person movement across courtyard, rampart stairs, moat bridge (`Setu`), Peth Village, Shantivan Garden, and hidden Gupt Bhuyar sanctuary with collision & camera raycasting.
- Working **Maha Dwar** gate (open/close toggle), dynamic **Day/Night cycle** (`Sunrise`, `Noon`, `Sunset`, `Night`, `Auto`), **Weather** (`Clear`, `Rain`, `Fog`), **Warrior Customizer**, **6 Collectible Scrolls**, and **Royal Notice Board**.
- Client-side `localStorage` persistence (`maratha_kingdom_save_v1`), responsive mobile touch controls in Portrait & Landscape, `Low`/`Medium`/`High` Graphics Quality presets, and WebGL fallback.

### Current Limitations
- **Client-Side SPA Rendering:** Pages hydrate in the browser rather than using SSR/SSG pre-rendering.
- **Contact Form Delivery:** Performs client-side validation and opens a pre-filled `mailto:` draft instead of posting to a backend mail server.
- **Local Progress Scope:** Exploration progress and character customization are saved per browser via `localStorage`.

### Future Improvements
- Add static pre-rendering (`vite-ssg`) or hybrid route snapshots for richer search snippets.
- Connect the Contact form to a serverless email API endpoint with rate limiting alongside the `mailto:` fallback.

---

## Contributing

Contributions, bug reports, and UI/accessibility suggestions are welcome:
1. Fork the repository and create a feature branch (`git checkout -b fix/short-description`).
2. Keep existing portfolio data strictly accurate (no fabricated credentials or awards).
3. Run `npm run build` (`tsc && vite build`) and verify both **3D Mode** and **Recruiter Mode** before opening a Pull Request.

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details (`Copyright (c) 2026 AdityaTayde30`).

---

## GitHub Topics

Add these topics under **About -> Topics** in GitHub (`nextjs` omitted since this project uses React + Vite):

`personal-portfolio` `threejs` `react` `typescript` `3d-portfolio` `web-development` `google-search-console`
