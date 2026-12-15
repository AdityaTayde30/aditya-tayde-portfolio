# Security & Privacy Audit — Adityagad Portfolio

**Repository:** `https://github.com/AdityaTayde30/aditya-tayde-portfolio`  
**Live Deployment Checked:** `https://aditya-tayde-portfolio.vercel.app/`  
**Audit Date:** 2026-12-15  

---

## 1. Executive Summary

A full security, secrets, dependency, and public asset privacy audit was performed across the local repository, built `dist/` bundle, Git commit history, and live hosting endpoint.

- **Critical PII Exposure Identified & Remediated Locally:** `11` image files previously stored in `public/documents/` contained personal government documents, identity details, QR/barcodes, signatures, academic PRN/grade sheets, or third-party student contact information. All `11` files have been **permanently removed** from `public/documents/` and `dist/documents/`, and matching frontend metadata in `src/data/portfolio.ts` was replaced with redacted placeholders (`isPrivateProtected: true`).
- **Git History & Live Hosting Exposure (Action Required):** Git commit `a7cc806` introduced all `15` original `public/documents/` blobs into repository history, and `HEAD` against `https://aditya-tayde-portfolio.vercel.app/documents/doc_personal_p6.jpg` currently still returns `HTTP/2 200` on the previously deployed Vercel revision. History cleanup + redeployment are required before considering the exposure closed.
- **Dependencies & Secrets:** `npm audit --omit=dev` reported **0 vulnerabilities**. Source scans for hardcoded API keys (`AIza*`, `sk-*`, `ghp_*`, `AKIA*`) returned **0 matches**.

---

## 2. File-by-File Audit of `public/documents/`

> Strictly no personal IDs, registration numbers, dates of birth, third-party names, emails, phone numbers, QR payloads, or signatures are printed in this report.

| Filename | Document Classification | Sensitive Elements Observed | Action Taken |
| :--- | :--- | :--- | :--- |
| `doc_personal_p1.jpg` | Civil Birth Record | Government civil registration record & family/birth data | **Deleted** |
| `doc_personal_p2.jpg` | Category & Non-Creamy Layer Govt Record | Government barcodes, certificate serials & official seals | **Deleted** |
| `doc_personal_p3.jpg` | Age, Nationality & Domicile Record | Government barcodes, seal & residential sub-district info | **Deleted** |
| `doc_personal_p4.jpg` | MS-CIT State Certificate | Barcode, candidate portrait photo, handwritten signature & serials | **Deleted** |
| `doc_personal_p5.jpg` | School Leaving Certificate | Student registration ID & transfer/birth details | **Deleted** |
| `doc_personal_p6.jpg` | National Identity Card | National UID identity card scan | **Deleted** |
| `doc_personal_p7.jpg` | Personal Campus Visit Photos | Personal photographs (non-certificate asset) | **Deleted** |
| `doc_school_college_p1.jpg` | State Drawing Examination Certificate | Government QR verification code, Director signature & ref number | **Deleted** |
| `doc_school_college_p4.jpg` | Hackathon Team Nomination Letter | **Third-party students' full names, personal emails, mobile numbers**, Dean signature & registration ID | **Deleted** |
| `doc_school_college_p6.jpg` | University Sem I Grade Statement | University PRN, mother's name, portrait photo, Controller signature & serial | **Deleted** |
| `doc_school_college_p7.jpg` | University Sem I & II Grade Statement | University PRN, mother's name, portrait photo, Controller signature & serial | **Deleted** |
| `doc_satkaam_p1.jpg` | Campus to Corporate Certificate (Set B) | None (clean institutional course completion certificate) | **Retained (`125 KB`)** |
| `doc_school_college_p2.jpg` | MTSE 2025-26 Participation Certificate | None (public coaching center competition participation) | **Retained & Compressed (`238 KB`)** |
| `doc_school_college_p3.jpg` | MTSE Recognition Trophy Photo | None (public competition memento plaque) | **Retained & Compressed (`224 KB`)** |
| `doc_school_college_p5.jpg` | SIBSA Certificate of Appreciation | None (clean campus club appreciation certificate; no PRN/QR/photo) | **Retained & Compressed (`270 KB`)** |

---

## 3. Frontend & Build Verification

- **Hard Deletion, Not CSS Hiding:** Sensitive files were deleted from `public/documents/` with `rm -f` and rebuilt into `dist/documents/`. `ls -lh dist/documents/` confirms **only the 4 safe images** remain in build output (`total 1920` blocks, ~857 KB across 4 files).
- **Redacted DOM Placeholders (`src/data/portfolio.ts` & `src/components/PortfolioSections.tsx`):** Protected entries (`isPrivateProtected: true`) render `Private Government Record Protected` cards without `<img src>`, modal lightbox triggers, PRNs, civil dates, or serial numbers.
- **Playwright Automated DOM Check:** Inspected all `13` portfolio tabs after build; confirmed `10` protected placeholder indicators and **`pii_leak_detected: false`** across rendered DOM text and inner HTML.

---

## 4. Secrets & Dependency Vulnerabilities

| Check | Command / Scope | Observed Result |
| :--- | :--- | :--- |
| Production Dependency Audit | `npm audit --omit=dev` | **0 vulnerabilities found** |
| Exposed Credentials / Keys | Regex scan across `src/`, `index.html`, `public/` | **0 matches** (`AIza*`, `sk-*`, `ghp_*`, `AKIA*`) |
| Contact Form Handling | `src/components/PortfolioSections.tsx` | Client-side validation + `mailto:` handoff; no backend secret or unescaped API endpoint |

---

## 5. Git History & Hosting Remediation Recommendations

### Finding
- Git commit `a7cc806` (`Add Adityagad 3D Maratha portfolio, badges, documents & open-world game`) committed all `15` original files under `public/documents/` into Git history.
- Live hosting probe (`curl -sI https://aditya-tayde-portfolio.vercel.app/documents/doc_personal_p6.jpg`) returned **`HTTP/2 200`**, confirming the previously deployed Vercel build and edge CDN still serve those paths until purged/redeployed.

### Recommended Remediation Steps (Requires Owner Confirmation)
1. **Rewrite Git History (`git-filter-repo`):** Strip all `11` deleted filenames from every historical commit before force-pushing `main`:
   ```bash
   git filter-repo --invert-paths \
     --path public/documents/doc_personal_p1.jpg \
     --path public/documents/doc_personal_p2.jpg \
     --path public/documents/doc_personal_p3.jpg \
     --path public/documents/doc_personal_p4.jpg \
     --path public/documents/doc_personal_p5.jpg \
     --path public/documents/doc_personal_p6.jpg \
     --path public/documents/doc_personal_p7.jpg \
     --path public/documents/doc_school_college_p1.jpg \
     --path public/documents/doc_school_college_p4.jpg \
     --path public/documents/doc_school_college_p6.jpg \
     --path public/documents/doc_school_college_p7.jpg
   git push --force origin main
   ```
2. **Deploy Clean Build to Vercel & Delete Old Deployments:** Once the repository push succeeds and Vercel deploys the clean build, **delete or restrict access to older Vercel preview/production deployment URLs** in the Vercel Dashboard so immutable deployment URLs cannot still serve commit `a7cc806` assets.
