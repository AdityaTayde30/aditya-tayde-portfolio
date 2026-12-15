# Performance & Mobile Optimization Report — Adityagad Portfolio

**Build Tool:** Vite `v6.4.6`  
**Audit Date:** 2026-12-15  

---

## 1. Bundle & Code-Splitting Metrics

Measured from final `npm run build` (`task-803`, build time `5.65s`):

| Chunk / Asset | Uncompressed | Gzipped | Purpose |
| :--- | :--- | :--- | :--- |
| `dist/index.html` | `6.60 kB` | `2.27 kB` | SEO head, JSON-LD, `<noscript>` fallback, entry HTML |
| `dist/assets/index-CTiyd1qK.css` | `31.10 kB` | `6.11 kB` | Tailwind utility & theme stylesheet |
| `dist/assets/MarathaFortScene-FZwMl2dd.js` | `42.00 kB` | `12.49 kB` | Lazy-loaded 3D world scene logic |
| `dist/assets/motion-BlmBS_Iu.js` | `119.50 kB` | `39.48 kB` | Framer Motion transitions |
| `dist/assets/index-cLqAbVO9.js` | `180.80 kB` | `40.45 kB` | App shell, UI overlays, portfolio data & sections |
| `dist/assets/r3f-UNOylqQW.js` | `289.41 kB` | `93.58 kB` | React Three Fiber & Drei helpers (lazy chunk) |
| `dist/assets/three-BH2IQwP8.js` | `687.56 kB` | `177.22 kB` | Three.js engine core (lazy chunk) |

### Key Bundle Observation
- Three.js (`687.56 kB`), R3F/Drei (`289.41 kB`), and `MarathaFortScene` (`42.00 kB`) are split into lazy-loaded chunks separate from the main shell (`180.80 kB`), keeping initial gate load fast (`gate_ready_ms: 393 ms` in headless Chromium).

---

## 2. 3D Engine & Texture Optimizations Implemented

| Optimization | Before | After | Impact |
| :--- | :--- | :--- | :--- |
| `SaffronFlag` Material & Textures | Individual `CanvasTexture` + `MeshStandardMaterial` per flag instance | Single cached `sharedSaffronClothMat` across all flags + `useEffect` geometry disposal | Eliminates ~20 duplicate texture/program uploads |
| `SaffronFlag` Geometry & Per-Frame CPU | `12x6` grid + `geom.computeVertexNormals()` inside every `useFrame` | `8x2` grid + precomputed normals (Z-wave only) | Cuts vertex count & removes per-frame tangent/normal loop |
| `SahyadriMountains` Foliage | `62` trees × 3 canopies (`dodecahedronGeometry` `detail=1`) | `detail=0` on all tiers; `32` trees when `graphicsQuality === 'low'` | Reduces hillside foliage triangle count substantially |
| Dynamic Scene `PointLight` Shaders | `5` simultaneous shadow/torch `PointLight`s at all presets | Central courtyard torch light always on; outer 4 lights gated to `'high'` quality | Lowers fragment shader complexity on mobile GPUs |
| `Low` Quality Canvas AA & Shadows | `antialias: true` even on `'low'` preset | `antialias: props.graphicsQuality !== 'low'`, `shadows={false}` on `'low'`, `dpr=[1, 1]` | Reduces mobile fill-rate pressure on low-end devices |
| GPU Memory Disposal | Missing unmount disposal on procedurally generated textures & materials | Explicit `.dispose()` hooks in `MarathaFortScene.tsx` and `MarathaWarrior.tsx` | Prevents WebGL memory growth when customizing/remounting |
| Certificate Image Compression | `doc_school_college_p2/p3/p5.jpg` (`482 KB`, `452 KB`, `525 KB`) | Resized to max `1280px` & compressed (`238 KB`, `224 KB`, `270 KB`) | ~50% smaller payload for remaining vault images |

---

## 3. Observed Runtime & Mobile Measurements (`vite preview`, Headless Chromium + SwiftShader)

| Metric | Observed Measurement | Notes |
| :--- | :--- | :--- |
| Entry Gate Ready Time (`gate_ready_ms`) | `393 ms` | Time to interactive `"Start"` screen |
| 3D Scene Mount (`canvas_ready_ms`) | `6,139 ms` (after clicking `"Start"`) | Under CPU-emulated SwiftShader WebGL + full scene shader compile |
| Software-Rendered WebGL (`swiftshader_fps`) | `0.36 – 1.5 FPS` | Measured in CPU-emulated headless SwiftShader (no hardware GPU; expected low rate under software rasterization) |
| Mobile Portrait Layout (`390x844`, touch) | `0` horizontal overflow, `0` page errors | Joystick, Walk/Run toggle & Jump button verified |
| Mobile Landscape Layout (`844x390`, touch) | `0` horizontal overflow, `0` page errors | Responsive controls fit cleanly without clipping |
| Lazy Images (`loading="lazy"`) | `80/80` loaded (`0` broken) | Verified across all `13` portfolio tabs after scroll |
