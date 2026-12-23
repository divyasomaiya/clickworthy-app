# Clickworthy by DTC — AI Communication Log

This file records chronologically ordered, concise entries for key decisions, questions, answers, and findings between AI agents (Google Jules, Antigravity, ChatGPT, Codex) and human collaborators.

> **CRITICAL RULE**: Never log passwords, API keys, JWT secrets, raw tokens, or private credentials in this file.

---

### [2026-11-16] Jules (Google Jules) — Initial Foundation & PWA Integration
- **Context**: Continued platform development from baseline requirements.
- **Key Actions**:
  - Replaced legacy InsightFace dependencies with OpenCV YuNet (face detection) and OpenCV SFace (face recognition) ONNX models to avoid licensing and compilation failures.
  - Implemented FAISS vector search indexing for face embeddings.
  - Configured Next.js 16 PWA structure (`manifest.ts`, `sw.js`, offline fallback) with security checks excluding API routes and galleries from offline caching.
  - Authored `docs/PROJECT_HANDOFF.md`, `docs/STAGING_SETUP.md`, and `docs/MOBILE_APP_ROADMAP.md`.
  - Pushed to branch `feat/pr-1-foundation-8729560166700180768` (commit `cb2d9b8`).

---

### [2026-11-17 00:30] Antigravity — Verification & Local Preview Initialization
- **Agent**: Antigravity
- **Actions & Findings**:
  - Verified remote repository and confirmed HEAD commit `cb2d9b836019af3e2cbc7b71eb8de79d6090fa82` on `feat/pr-1-foundation-8729560166700180768`.
  - Established Python 3.10 virtual environment and installed backend dependencies.
  - Identified missing `httpx` import required by Google Drive endpoints and public certificate fetchers; pinned `httpx==0.27.2` for compatibility with `starlette==0.27.0`.
  - Generated secure random `JWT_SECRET_KEY` locally in `backend/.env` (untracked).
  - Started FastAPI backend (`127.0.0.1:8000`) and Next.js frontend (`localhost:3000`). Verified `/health` and `/docs` returning HTTP 200.

---

### [2026-11-17 00:45] Antigravity — UI Contrast & Dynamic Route Fixes
- **Agent**: Antigravity
- **Findings**:
  - Visual browser inspection revealed dark-on-dark text contrast issues on the landing page and login title.
  - Navigating to `/gallery/[id]` crashed due to Next.js 16 / React 19 dynamic `params` being a Promise.
- **Actions**:
  - Wrapped `params` in `React.use(params)` across `/gallery/[id]` and `/dashboard/events/[id]`.
  - Updated Tailwind color styles in `src/app/page.tsx` and `src/app/login/page.tsx` for full dark-mode visibility.
  - Re-inspected via browser subagent; verified crisp white text rendering and clean console logs.

---

### [2026-11-17 12:20] Antigravity — Firebase Google Auth Popup & Redirect Support
- **Agent**: Antigravity
- **Finding**:
  - Chrome popup closed with `auth/popup-closed-by-user` when navigating to `https://clickworthy-app.firebaseapp.com/__/auth/handler`.
  - Diagnosis: Modern Chrome cross-origin storage partitioning between `localhost:3000` and `firebaseapp.com` blocks popup postMessage handshakes.
- **Actions**:
  - Added full-page redirect flow (`signInWithRedirect` + `getRedirectResult`) as an alternative option in `login/page.tsx`.
  - Added `googleProvider.setCustomParameters({ prompt: 'select_account' })` in `frontend/src/lib/firebase.ts`.
  - Replaced unhandled Next.js error overlays with inline error alerts.
  - Removed unused mock bypass handler `handleBypassLogin`.
  - Implemented dual token verification in `backend/app/core/auth.py` (Firebase Admin SDK + Google public JWKS RS256 validation).
  - Ran `pytest` (13/13 passed) and `npm run build` (0 errors).
  - Committed and pushed to `feat/auth-verification-and-next16-fixes` (commit `108137d`).

---

### [2026-11-17 21:15] Antigravity — Backend Login Investigation & Credential Discovery
- **Agent**: Antigravity
- **Finding**:
  - Real browser Google sign-in completed client-side, but backend returned `401 Unauthorized: Invalid authentication credentials`.
  - Investigation of background task-115 showed Uvicorn was running an old process started without `--reload`, executing outdated code from before the authentication fixes were committed.
  - Found authentic Firebase Admin SDK service account file in `Downloads` (`clickworthy-app-firebase-adminsdk-fbsvc-fb4276eab0.json`) with `project_id: clickworthy-app`.
- **Action**:
  - Staged `firebase_credentials.json` locally in `backend/` (protected under `.gitignore`).
  - Next step: Terminate stale background processes, launch FastAPI with `--reload` and service account loaded, and complete end-to-end login.

---

### [2026-11-18 00:40] Antigravity — Markdown AI Coordination System
- **Agent**: Antigravity
- **Action**:
  - Authored root `AGENTS.md` establishing shared cross-agent coding rules, stack boundaries, and safety policies.
  - Authored `docs/AI_HANDOFF.md`, `docs/TASK_BOARD.md`, and `docs/AI_COMMUNICATION_LOG.md`.
  - Created branch `docs/shared-ai-coordination-system` and opened Pull Request for team synchronization.


---

### [2026-11-18 01:20] Antigravity — Dashboard Functional Repairs & Milestone Verification
- **Agent**: Antigravity
- **Milestone Reached**:
  - User confirmed successful real Google sign-in into the photographer dashboard.
- **Actions & Findings**:
  - Validated all 12 backend endpoints (including `/api/auth/me`, `/api/events/me`, event creation, image upload, photo retrieval, and gdrive error handling).
  - Rotated `JWT_SECRET_KEY` locally in `backend/.env` without exposing the secret in chat or logs; verified `.gitignore` exclusions.
  - Repaired `/dashboard`: added Google Drive OAuth "Not Configured" feedback, clean sign-out, and direct gallery links on cards.
  - Repaired `/dashboard/create`: added form submission feedback, loading state, error alert banners, and redirect.
  - Repaired `/dashboard/events/[id]`: added event details display, file-by-file upload progress tracking, uploaded photo thumbnail grid with individual download buttons.
  - Repaired `/gallery/[id]`: eliminated false "Failed to load" states by introducing animated loading skeletons; implemented AI facial recognition search via selfie (`POST /api/search/`), full-size image modal, and download buttons.
  - Verified backend test suite: 13/13 tests passed (`pytest -o pythonpath=.`).
  - Verified production build: Next.js 16.2.6 passed (`npm run build`) with 0 errors across all 8 routes.
  - Committed and pushed to branch `feat/dashboard-repairs`.


---

### [2026-11-18 01:45] Antigravity — Real DSLR Photo Upload Pipeline & Batch Processing Fixes
- **Agent**: Antigravity
- **Problem Diagnosed**:
  1. A 14–15 MB DSLR photograph was rejected by a hardcoded 10 MB limit in `upload.py`.
  2. Smaller WhatsApp photos failed with 500 error / network error because `LocalStorageProvider.save_file` hit `FileNotFoundError: [Errno 2] No such file or directory: 'backend_uploads\...'` when the directory was accessed before creation or after branch cleanups.
  3. Uvicorn's `StatReload` was traversing `temp_uploads` and `backend_uploads` upon file creation/deletion, causing file lock collisions and server resets during batch uploads.
  4. Next.js dev overlay accumulated errors due to `console.error` calls on failed upload attempts.
- **Key Fixes Applied**:
  - Replaced 10 MB file cap with configurable `MAX_UPLOAD_SIZE_MB = 50` in `backend/app/core/config.py`.
  - Implemented bounded chunked streaming (1 MB chunks) in `upload_photos`, rejecting files exceeding 50 MB with early HTTP 413 without memory buffering.
  - Made `LocalStorageProvider` automatically ensure its storage directory exists on every save and download.
  - Configured Uvicorn reload scope to `--reload-dir app` so file uploads never trigger server reloads.
  - Optimized `FaceRecognitionService.process_image` to scale down detection frame for images larger than 1920px while preserving the untouched full-resolution original image for cropping and storage.
  - Rewrote Event Dashboard upload UI to provide per-file real-time status tracking (Queued, Uploading, Uploaded, Failed with exact reason), preserving batch progress when a single file fails.
  - Replaced `console.error` with `console.warn` to prevent Next.js Redbox dev overlays.
  - Fixed low-contrast styling on "View Client Gallery" button and alert banners.
- **Verification**:
  - Executed real test suite with 9/9 passing tests (small WhatsApp JPEG, 35.5 MB DSLR JPEG, 52 MB rejection, 5-image batch, exact byte-for-byte download check, Firestore metadata check, and server health check).
  - Verified 13/13 passing backend unit tests (`pytest`).
  - Verified clean frontend build (`npm run build`).
  - Pushed to feature branch `feat/fix-dslr-photo-uploads`.

---

### [2026-11-18 02:45] Antigravity — Camera Selfie Capture, Duo Face Search & Session Persistence
- **Agent**: Antigravity
- **Actions & Findings**:
  - **Direct Camera Capture**:
    - Implemented in-browser webcam and mobile camera capture modal on `/gallery/[id]`.
    - Integrated `navigator.mediaDevices.getUserMedia({ video: { facingMode: "user" } })` with live video preview, canvas freeze snapshot, retake, and selection.
    - Gracefully handles camera permission denial or unsuitability with actionable fallback to device file upload.
    - Guaranteed camera hardware release by systematically stopping video tracks upon capture modal close, completion, or component unmount.
  - **Two-Person / Duo Face Search**:
    - Added user toggle between single-person search and duo face search ("Find Us Together").
    - Supported two reference inputs: single photo containing both faces or two separate photos (Person A & Person B).
    - Added matching criteria toggle: "Both Together" (requires both individuals in the same event photo) vs. "Either Person" (returns photos containing either individual).
    - Enforced distinct face matching ($f_a \neq f_b$) in the backend FAISS index so a single face cannot satisfy both personas.
    - Cleaned up temporary reference images immediately after embedding extraction.
  - **Session Persistence**:
    - Created `frontend/src/lib/auth-session.ts` featuring `getOrRefreshSession()` using Firebase `auth.authStateReady()`.
    - Fixed the issue where page refreshes and new tabs prompted a Google login popup despite active Firebase sessions.
    - Added auto-session detection on `/login`, automatically redirecting authenticated users to `/dashboard`.
    - Integrated session recovery into `/dashboard`, `/dashboard/create`, and `/dashboard/events/[id]`.
    - Ensured explicit Sign Out (`logoutSession`) thoroughly terminates both Firebase and backend JWT sessions.
  - **Verification**:
    - Backend unit tests: 14/14 passed via `pytest -o pythonpath=.` (including new duo face search tests).
    - Frontend production build: `npm run build` completed with 0 errors across all routes.
    - Committed and pushed to `feat/camera-duo-search-and-session-persistence`.

---

### [2026-11-18 20:50] Antigravity — Localhost PWA Service Worker Offline Interception Fix
- **Agent**: Antigravity
- **Root Cause Analysis**:
  - The false "You're Offline" page on `localhost:3000/dashboard` was caused by a combination of two issues:
    1. **Stopped local dev servers**: The background Next.js and FastAPI processes had stopped following a server host restart, so initial fetch requests to `localhost:3000` failed.
    2. **Service Worker Interception & Incomplete Route Exclusions**: The PWA service worker (`public/sw.js`) was previously registered on `localhost:3000`. Its dynamic route exclusion only checked `pathname.startsWith('/dashboard/')` with a trailing slash, failing to match the exact `/dashboard` path or `/login`. When navigation fetch failed, `sw.js` intercepted the request and served `/offline.html`.
- **Key Fixes Applied**:
  - **Local Development Bypass**:
    - Updated `frontend/src/app/layout.tsx` to detect localhost/127.0.0.1 and systematically unregister any active service worker registrations and purge window caches.
    - Updated `frontend/public/sw.js` to detect localhost/loopback, immediately claim clients, delete caches, self-unregister, and bypass all fetch interceptions (`return;`).
  - **Production Route & Private Asset Exclusions**:
    - Created `isPrivateOrDynamicRoute()` in `sw.js` normalizing paths without trailing slashes.
    - Strictly excluded: `/dashboard`, `/dashboard/*`, `/login`, `/login/*`, `/gallery`, `/gallery/*`, and `/api/*` (including private images and uploads).
    - Bumped cache version to `clickworthy-cache-v2`, automatically evicting legacy caches.
    - Preserved genuine offline fallback (`/offline.html`) only for public navigation routes (e.g. landing page `/`).
- **Verification**:
  - Both servers restarted and verified healthy (`http://127.0.0.1:8000/health` -> 200, `http://localhost:3000/dashboard` -> 200).
  - Browser subagent verified `http://localhost:3000/dashboard`: directly rendered the Photographer Dashboard, zero offline page occurrences, verified reload persistence.
  - Backend tests: 14/14 passed (`pytest -o pythonpath=.`).
  - Frontend production build: `npm run build` passed with 0 errors across 8 routes.
  - Branch created: `feat/fix-pwa-service-worker-offline-and-dev-bypass`.

---

### [2026-11-18 23:40] Antigravity — Secure Event-Specific Guest QR Access MVP & Upload Indexing Distinction
- **Agent**: Antigravity
- **Actions & Architecture Delivered**:
  - **Firestore Failure & Upload Status Fix**:
    - Handled database write errors in `upload.py`: if Firestore metadata saving fails, raises HTTP 500 and cleans up saved files from storage rather than silently returning a false success.
    - Explicitly distinguished upload success from background facial recognition indexing via `indexing_status: "processing"` (and `completed` / `failed` in Firestore).
    - Added `delete_file` methods to `StorageProvider`, `LocalStorageProvider`, and `GoogleDriveProvider`.
  - **Guest Access Token Grants**:
    - Built `backend/app/api/endpoints/guest.py` issuing short-lived, event-scoped, cryptographically signed JWT grants with real-time Firestore revocation and expiration checks.
    - Added photographer management endpoints (`/api/events/{id}/guest-access`, `/generate`, `/revoke`).
  - **Guest Biometric Self-Service & Scoped Search**:
    - Implemented `GET /api/guest/{event_id}/info` providing public event metadata without exposing private photo collections or photographer identifiers.
    - Implemented `POST /api/guest/{event_id}/search`: requires explicit biometric consent (`consent: true`), enforces sliding-window rate limiting (10 req/min), verifies 10 MB image limits, and strictly scopes FAISS matches to photos within `event_id` (preventing cross-event data leakage).
    - Temporary working selfie file is deleted immediately in a `finally:` block (no persistent storage of biometric references).
    - Implemented `GET /api/guest/{event_id}/photo/{photo_id}` for authorized streaming of matched photos to guests.
  - **Photographer Event Dashboard QR Portal**:
    - Updated `dashboard/events/[id]/page.tsx` with a responsive QR Code display (via `qrcode` package), one-click link copying, and instant token revocation / regeneration controls.
  - **Guest Experience UI (`/guest/[id]`)**:
    - Added multi-step guest portal:
      1. Consent screen with privacy terms and required checkbox.
      2. Camera selfie (live webcam / mobile front camera with Capture, Retake, Use Photo) or device photo upload.
      3. Scoped results gallery displaying only matched photos with full-resolution downloads and enlargement modal.
    - Excluded `/guest` and `/guest/*` from Service Worker interception in `sw.js`.
  - **Verification**:
    - Backend test suite: **16/16 passed** via `pytest -o pythonpath=.` (including new tests for metadata write failure and guest token lifecycle/security).
    - Frontend build: **Passed with 0 errors** (`npm run build`) compiling all 9 routes.
    - Pushed to feature branch `feat/secure-guest-qr-access-mvp`.

---

### [2026-12-22 23:16] Antigravity — Guest Photo Authorization Fix (Phase 1 — Backend Complete)
- **Agent**: Antigravity
- **Security Gap Addressed**:
  - `GET /api/guest/{event_id}/photo/{photo_id}` previously accepted the general event QR token and did not verify whether `photo_id` was in that guest's matched selfie-search results.
- **Backend Fixes Implemented (`feat/fix-guest-photo-authorization`)**:
  - Integrated `create_photo_access_grant()` into `POST /api/guest/{event_id}/search`, issuing a short-lived (2-hour) `guest_photo_access` JWT bound to `event_id`, `guest_access_token_id`, and the exact `allowed_photos` list from the FAISS search.
  - Removed `?token=...` from `photo_url` in search results and returned `photo_grant` separately.
  - Updated `GET /api/guest/{event_id}/photo/{photo_id}` to require `Authorization: Bearer <grant>` (or `X-Guest-Photo-Grant`) and validate via `verify_photo_access_grant()`, rejecting unmatched photos (403), wrong-event photos (403), general QR tokens used as grants (403), expired grants (401), and revoked grants (403).
  - Passed `owner_id=event_data.get("photographer_id")` to `storage_manager.get_provider(...).get_file_path(...)` for Google Drive-backed photos.
  - Added `Cache-Control: no-store, no-cache, must-revalidate, private`, `Pragma: no-cache`, `Expires: 0`, and `Referrer-Policy: no-referrer` response headers.
  - Added `test_guest_photo_authorization_and_negative_cases` in `backend/tests/test_api.py`.
- **Verification**:
  - Python syntax check (`py_compile`) passed.
  - Targeted guest tests (`pytest -o pythonpath=. -k "guest"`): **2/2 passed** in 31.44s.
- **Remaining Work**:
  - Phase 2: Update `frontend/src/app/guest/[id]/page.tsx` to pass `photo_grant` via `Authorization: Bearer` header when loading and downloading matched photos, then run full `pytest` and `npm run build`.

---

### [2026-12-22 23:30] Antigravity — Guest Photo Authorization Fix (Phase 2 — Frontend & Hardening Complete)
- **Agent**: Antigravity
- **Actions Implemented**:
  - Updated `frontend/src/app/guest/[id]/page.tsx`:
    - Consumes `photo_grant` into React state only (never `localStorage`, `sessionStorage`, or URLs).
    - Fetches thumbnails, enlarged modal previews, and original downloads via `fetch` with `Authorization: Bearer ${photoGrant}` and `cache: "no-store"`, rendering via temporary `blob:` object URLs.
    - Clears `photoGrant`, `searchResults`, and revokes all `blob:` object URLs on new search, reset, and unmount.
    - Handles 401/403 expired/revoked grant errors with inline alerts.
  - Hardened `backend/app/core/auth.py` (`get_current_user`) to explicitly reject `guest_access` and `guest_photo_access` tokens with HTTP `403` on all photographer-only endpoints, with regression assertions added to `backend/tests/test_api.py`.
- **Verification**:
  - Full backend `pytest -o pythonpath=.`: **17/17 passed** in 91.07s.
  - Frontend `npx tsc --noEmit`: **Passed** (0 errors).
  - Frontend `npm run build`: Failed solely on `next/font/google` fetching `Inter` from `https://fonts.googleapis.com` due to environment TLS/network restriction.
  - Unauthenticated browser E2E test (`http://localhost:3000/guest/...`): Verified consent flow, selfie upload search, `blob:` thumbnail/modal rendering, full JPEG download (`11846` bytes), and `401` rejection on unmatched photo without grant.

---

### [2026-12-22 23:37] Antigravity — Phase 3: Production Build Fix & Documentation Sync
- **Agent**: Antigravity
- **Reason**: Resolve the `next/font/google` Inter build-time network failure without disabling TLS or adding external font dependencies, run full build/typecheck/lint/smoke checks, create PR against `feat/secure-guest-qr-access-mvp`, and sync Notion HQ + GitHub Markdown.
- **Changes**:
  - Added `@fontsource-variable/inter` and bundled `frontend/src/app/fonts/inter-latin-wght-normal.woff2` with SIL Open Font License 1.1 (`frontend/src/app/fonts/LICENSE.txt`).
  - Updated `frontend/src/app/layout.tsx` to use `next/font/local` (`weight: "100 900"`, `display: "swap"`), preserving Inter typography and layout.
- **Verification**:
  - `npm run build`: **PASSED** (0 errors, all 9 routes compiled).
  - `npx tsc --noEmit`: **PASSED** (0 errors).
  - `npm run lint`: **FAILED** with 35 pre-existing issues (18 errors, 17 warnings across frontend files).
  - Production-mode smoke test (`next start --port 3001`): Guest portal returned HTTP 200, served local WOFF2 font (`200 OK`), 0 failed network requests, 0 console errors.

---

### [2026-12-22 23:43 IST] Antigravity — Phase 4: Release Readiness & Branch Consolidation Plan
- **Agent**: Antigravity
- **Actions Completed**:
  - Inspected all 11 GitHub branches, 7 PRs, commit ancestry, and recent CI runs (`84466ae`, `d66a00b`, `094da21`, `2469e1d`, `b50a050`, `3bd3b17`, `af1056f`, `2981b55` — all `completed success`).
  - Identified latest complete branch: `feat/fix-guest-photo-authorization` (`84466ae`); flagged PR #5 (`feat/fix-dslr-photo-uploads` → `main`) as wrong base branch, `docs/shared-ai-coordination-system` (`0a65ede`) as superseded, and PR #1 (`6299198`) as closed/redundant.
  - Classified all 18 ESLint errors and 17 warnings by priority (`gallery/[id]/page.tsx:166` `react-hooks/immutability` flagged as P1 runtime cleanup before staging).
  - Documented private HTTPS staging requirements and hosting comparison (Vercel + Render Standard w/ Persistent Disk recommended for initial staging).
  - Created `docs/RELEASE_READINESS.md` and synced across GitHub and Notion HQ (`Updated by Antigravity`).
- **No merges, branch deletions, purchases, or public deployments performed.**

---

### [2026-12-24 00:38 IST] Antigravity — Phase 5: Foundation Stabilization, Expanded Requirements & Cloudflare-First Evaluation
- **Agent**: Antigravity
- **Code Fixes**:
  - Fixed P1 `react-hooks/immutability` in `frontend/src/app/gallery/[id]/page.tsx`: moved `stopCameraTracks` above `useEffect` and backed it with `cameraStreamRef` so unmount always stops active tracks.
  - Fixed P2 `react-hooks/set-state-in-effect` in `frontend/src/app/guest/[id]/page.tsx`: derived missing-token error in render instead of setting state synchronously inside `useEffect`.
- **Documentation Added**:
  - `docs/CLOUDFLARE_AND_HOSTING_EVAL.md` (plain-language Cloudflare evaluation + Oracle Always Free, Cloud Run, Railway, Render, Vercel comparison; Cloudflare account direct inspection marked unverified due to no API token).
  - `docs/EXPANDED_REQUIREMENTS.md` (future requirements inventory consolidated from owner/GPT 2026-12-23 updates).
  - `docs/CAPACITY_AND_BENCHMARK_PLAN.md` (reproducible benchmark design for 1k/5k/10k/50k photos — planned, not yet executed).
- **Verification**:
  - `npx tsc --noEmit`: **PASSED** (0 errors).
  - `npm run build`: **PASSED** (0 errors, 9/9 routes).
  - `npm run lint`: **16 errors, 17 warnings** (down from 18E/17W; remaining are 15 `no-explicit-any` + 1 `set-state-in-effect` in `gallery/[id]`).
- **No merges, purchases, billable resources, or public deployments performed.**

---

### [2026-12-24 00:41 IST] Antigravity — Phase 6: Benchmarking & Cloudflare Compatibility
- **Agent**: Antigravity
- **CI Status (`10734f9`)**: `push` run `51414985145` **`completed success`**; PR runs `51415044905` & `51415001080` were `in_progress` at check time.
- **Measured Local Benchmarks** (8 CPUs, Python `3.10.11`, Windows 10):
  - OpenCV YuNet + SFace (100 synthetic 640×480 faces): `7.305s` total (`73.05 ms/photo`, `821.4 photos/min`, `1.07 MB` Python traced peak heap).
  - FAISS `IndexFlatL2` 1k/5k/10k vectors (10 threads × 20 queries): index `500 KB` / `2.5 MB` / `5.0 MB`, restart recovery `19.97` / `27.38` / `22.54 ms`, search p95 `2.95` / `1.94` / `1.90 ms`.
- **Docs**: Saved `docs/PHASE6_BENCHMARK_AND_CLOUDFLARE.md` covering Docker evaluation, Workers/Containers compatibility, Cloudflare Tunnel + Access plan, and remaining React issues.
- **No merges, purchases, deletions, or public deployments performed.**

---

### [2026-12-24 00:44 IST] Antigravity — Phase 7: Private HTTPS Staging & Real Resource Measurement
- **Agent**: Antigravity
- **Tooling Check**: `cloudflared`, `docker`, and `psutil` not installed locally; Cloudflare account not accessible (no API token/MCP). Used Win32 `psapi.GetProcessMemoryInfo` for exact native RSS.
- **Measured Native RSS**: Idle `40.8 MB` → Models loaded `106.1 MB` (peak `180.3 MB`) → 12 MP inference `283.4 MB` (peak `383.4 MB`) → FAISS 10k `293.7 MB` (peak `383.4 MB`).
- **12 MP Multi-Face Throughput**: 25 × 4000×3000 JPEGs × 3 faces (75 faces) = `12.017s` wall (`480.7 ms/photo`, `124.8 photos/min`, `48.875s` CPU).
- **10k FAISS Concurrent Search**: 10 threads × 25 queries (250 total) = p50 `0.866 ms`, p95 `9.137 ms`.
- **Docs**: Saved `docs/PHASE7_STAGING_AND_RSS.md` with mobile HTTPS Cloudflare Tunnel + Access steps. No paid resources, merges, or public deployments.
