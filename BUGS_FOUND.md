# Issues & Bugs Found — Adityagad Portfolio

**Audit Scope:** Codebase (`src/`), `public/`, build artifacts (`dist/`), runtime (Desktop & Mobile Chromium), Git history, and live site (`https://aditya-tayde-portfolio.vercel.app/`).  

---

## Critical

### 1. Public Exposure of Government Documents & Third-Party PII
- **Location:** `public/documents/` (`11` image scans), `src/data/portfolio.ts`
- **Issue:** Raw scans of government records (Birth Certificate, Caste/NCL, Age/Nationality/Domicile, National Identity Card, School Leaving Certificate), barcodes/QR codes, candidate/authority signatures, university PRNs/grade statements, personal campus photos, and a hackathon team nomination sheet exposing third-party students' names, emails, and mobile phone numbers were publicly served under `public/documents/` and `dist/documents/`.
- **Status:** **Fixed Locally** (`11` sensitive files deleted via `rm -f`; redacted `isPrivateProtected: true` placeholders rendered in `PortfolioSections.tsx`; `dist/documents/` verified clean).
- **Remaining:** Git commit `a7cc806` history still contains these blobs and the live Vercel deployment still returns `HTTP/2 200` on old deployed paths until rewritten/redeployed.

---

## High

### 2. Three.js Texture & Material GPU Memory Leaks
- **Location:** `src/three/MarathaFortScene.tsx`, `src/three/MarathaWarrior.tsx`
- **Issue:** Procedurally generated `CanvasTexture`s (`stone`, `cobble`, `wood`, `terrain`, cloth textures, warrior tunic/turban maps), `MeshStandardMaterial`s, `SaffronFlag` buffer geometries, and `SahyadriMountains` `plateauGeom` were allocated in `useMemo` without `.dispose()` cleanup hooks when `customization` changed or the canvas unmounted.
- **Status:** **Fixed** (Added `useEffect` cleanup hooks disposing textures, materials, and geometries cleanly).

### 3. Redundant 3D Flag Shaders, Per-Frame Normal Recomputation & Excessive Dynamic Point Lights
- **Location:** `src/three/MarathaFortScene.tsx` (`SaffronFlag`, `SahyadriMountains`, `TorchBrazier`)
- **Issue:** Each of `20+` flag banners allocated its own `CanvasTexture` + `MeshStandardMaterial` and ran `geom.computeVertexNormals()` every animation frame, while `5` simultaneous `PointLight` shaders + `62` high-detail (`detail=1`) tree canopies raised fragment/vertex load on mobile and software WebGL GPUs.
- **Status:** **Fixed** (Shared `getSharedSaffronClothMat()`, simplified cloth to `8x2`, dropped per-frame normal recomputation, set foliage `detail=0` with `32` trees on Low quality, and restricted secondary torch `PointLight` shaders to `graphicsQuality === 'high'`).

---

## Medium

### 4. Duplicate Overlapping Vertical Capsule Mesh in `DeccanHorse`
- **Location:** `src/three/LivingWorld.tsx` (`DeccanHorse`)
- **Issue:** An unrotated vertical `<capsuleGeometry>` overlapped the horizontal `[Math.PI / 2, 0, 0]` horse torso mesh, producing visible Z-fighting/vertical bulge geometry artifacts.
- **Status:** **Fixed** (Removed duplicate vertical capsule mesh).

### 5. Unguarded Lightbox Image Type in Document Vault Modal
- **Location:** `src/components/PortfolioSections.tsx`
- **Issue:** Document preview modal rendered `<img src={lightboxDoc.image} />` without guarding `lightboxDoc.image` after image paths became optional for protected documents.
- **Status:** **Fixed** (`{lightboxDoc.image && <img ... />}`).

### 6. Uncompressed Scanned Certificate JPEGs (~450–525 KB each)
- **Location:** `public/documents/doc_school_college_p2.jpg`, `p3.jpg`, `p5.jpg`
- **Issue:** High-resolution certificate JPEGs added ~1.46 MB across 3 files.
- **Status:** **Fixed** (Resized to max `1280px` edge & optimized at `q=76`, reducing them to `238 KB`, `224 KB`, and `270 KB`).

### 7. Client-Side `mailto:` Contact Form (No Backend Delivery API)
- **Location:** `src/components/PortfolioSections.tsx` (`Nazar Buruj / Contact`)
- **Issue:** Form validates inputs on-client and opens the visitor's mail client via `mailto:adityatayde111@gmail.com` rather than submitting directly through a server API.
- **Status:** **Documented (By Design for Static Vercel Hosting)** — works without secrets or backend exposure; optional serverless endpoint could be added later.

### 8. Unused Legacy Texture Helper Exports
- **Location:** `src/three/textures.ts`
- **Issue:** `4` backwards-compatible single-map wrappers (`createBasaltStoneTexture`, `createFlagstoneTexture`, `createTeakWoodTexture`, `createSahyadriTerrainTexture`) were unused anywhere in `src/`.
- **Status:** **Fixed** (Removed unused helper functions).

---

## Low

### 9. Remaining Unwired / External Repository Actions
- **GitHub Actions Workflow:** Created `.github/workflows/ci.yml` locally; remote CI execution requires pushing `main`.
- **GitHub Sidebar Topics / Description:** Repository metadata topics and description in GitHub UI need manual verification on GitHub.
