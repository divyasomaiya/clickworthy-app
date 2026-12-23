# Clickworthy by DTC — Phase 4 Release Readiness & Consolidation Plan

**Date**: 2026-12-22 23:43 IST  
**Author**: Antigravity  
**Latest Verified Branch**: `feat/fix-guest-photo-authorization` (`84466ae`)  
**Status**: Planning Only — No merges, branch deletions, purchases, or public deployments performed.

---

## 1. GitHub Branches, Ancestry & PR Consolidation Plan

### Linear Branch Ancestry
```text
main (879ce10)
 └─ feat/pr-1-foundation-8729560166700180768 (cb2d9b8)          [PR #2 open -> main]
     └─ feat/auth-verification-and-next16-fixes (108137d)        [PR #3 open -> pr-1-foundation]
         ├─ docs/shared-ai-coordination-system (0a65ede)         [No PR — superseded docs]
         └─ feat/dashboard-repairs (be03edd)                     [PR #4 open -> auth-verification]
             └─ feat/fix-dslr-photo-uploads (fd1e35d)            [PR #5 open -> main ❌ wrong base]
                 └─ feat/camera-duo-search-and-session-persistence (2981b55) [PR #6 open -> fix-dslr]
                     └─ feat/fix-pwa-service-worker-offline-and-dev-bypass (af1056f) [No PR]
                         └─ feat/secure-guest-qr-access-mvp (3bd3b17)                [No PR]
                             └─ feat/fix-guest-photo-authorization (84466ae)         [PR #7 open -> secure-guest-qr-access-mvp] ✅ LATEST
```

### Redundant / Closed / Mis-targeted Items
| Branch / PR | Issue | Recommended Action (Requires Owner Approval) |
| :--- | :--- | :--- |
| `feat/ai-event-photography-platform-242572072443678422` (PR #1, closed) | Early Jules prototype, superseded | Keep archived or delete after consolidation |
| `docs/shared-ai-coordination-system` (`0a65ede`) | Diverged docs-only branch; superseded by newer `docs/` in `84466ae` | Do not merge; archive after consolidation |
| PR #5 (`feat/fix-dslr-photo-uploads` → `main`) | Wrong base branch (targets `main`, skipping PR #2/#3/#4) | Retarget or close in favor of single rollup merge |
| `feat/fix-pwa-service-worker-offline-and-dev-bypass` (`af1056f`) | Already ancestor of `84466ae`, no PR | Included in rollup consolidation |
| `feat/secure-guest-qr-access-mvp` (`3bd3b17`) | Already ancestor of `84466ae`, no PR | Included in rollup consolidation |

### Safe Consolidation Plan
1. All active feature work is **linearly contained** inside `feat/fix-guest-photo-authorization` (`84466ae`).
2. **CI Verified**: All recent runs (`84466ae`, `d66a00b`, `094da21`, `2469e1d`, `b50a050`, `3bd3b17`, `af1056f`, `2981b55`) are **`completed success`**.
3. **Recommended Merge Path (owner-approved)**:
   - Either merge sequentially bottom-up (#2 → #3 → #4 → #5[retargeted] → #6 → #7), **or** create one clean rollup PR from `feat/fix-guest-photo-authorization` → `main` after owner review, then close superseded PRs #2–#6 without losing history.
   - Do **not** force-push or delete branches before `main` CI is green.

---

## 2. ESLint Classification (18 Errors, 17 Warnings)

| Priority | Rule | Count | Locations | Impact & Action |
| :--- | :--- | :---: | :--- | :--- |
| **P1 — Runtime** | `react-hooks/immutability` | 1 error | `gallery/[id]/page.tsx:166` | `stopCameraTracks` referenced before declaration in `useEffect` cleanup; could leave camera tracks open on unmount. **Fix before staging.** |
| **P2 — Correctness** | `react-hooks/set-state-in-effect` | 2 errors | `gallery/[id]/page.tsx:161`, `guest/[id]/page.tsx:86` | Synchronous `setState` in `useEffect` triggers extra renders. Low runtime risk; clean up opportunistically. |
| **P2 — Correctness** | `react-hooks/exhaustive-deps` | 1 warning | `login/page.tsx:113` | Missing `exchangeTokenAndRedirect` dependency. Low risk; test login redirect if touched. |
| **P3 — Typing** | `@typescript-eslint/no-explicit-any` | 15 errors | `dashboard/`, `gallery/`, `guest/`, `login/` | Type strictness only; no runtime/security impact. Defer mass refactor. |
| **P3 — Perf Hint** | `@next/next/no-img-element` | 7 warnings | `dashboard/events/[id]`, `gallery/[id]` | Intentional `<img>` for authenticated `blob:` URLs where `next/image` is unsuitable. Keep as-is. |
| **P4 — Cleanup** | `@typescript-eslint/no-unused-vars` | 9 warnings | `create/`, `events/[id]`, `dashboard/`, `login/`, `auth-session.ts` | Unused catch/state vars. Defer. |

---

## 3. Private HTTPS Staging Requirements & Hosting Comparison

### Key Requirements
- **HTTPS** (mandatory for mobile/laptop `getUserMedia` camera access).
- **Persistent Disk / Durable Storage** for FAISS index (`faces.index`, `faces_map.json`) and local uploaded photos until object storage (S3/GCS/R2) or validated Google Drive BYOS is wired.
- **Python 3.10+ RAM**: At least **1–2 GB RAM** recommended for OpenCV YuNet/SFace ONNX models + FAISS + concurrent DSLR uploads.
- **Secrets Management**: `JWT_SECRET_KEY`, `ENCRYPTION_KEY`, `FIREBASE_CREDENTIALS`, `NEXT_PUBLIC_FIREBASE_*`, `NEXT_PUBLIC_API_URL` configured solely as platform env vars (never committed).

### Frontend Hosting Options (Next.js 16)
| Option | Free / Staging Tier | Commercial Use | Est. Monthly Cost | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **Vercel** | Hobby (free, non-commercial) | Pro required (\$20/seat/mo) | \$0 (private test) / \$20 (prod) | **Recommended** for staging & prod |
| **Cloudflare Pages / Workers** | Generous free tier | Allowed | \$0–\$5 | Good alternative; check Next.js 16 adapter compatibility |
| **Netlify** | Starter free (credit limits) | Pro (\$19/mo) | \$0–\$19 | Viable alternative |

### Backend Hosting Options (FastAPI + OpenCV + FAISS)
| Option | Tier & Disk | RAM | Est. Monthly Cost | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **Render** (Standard + Disk) | Persistent Disk available (\$0.25/GB/mo) | 2 GB (`Standard`) | ~\$25 + disk | **Recommended** for first private HTTPS staging |
| **Railway** | Persistent Volume + Docker | Pay-as-you-go | ~\$10–\$20 | Good low-friction staging option |
| **Google Cloud Run** | Ephemeral disk only (needs GCS/Qdrant for FAISS) | 1–2 GiB | \$0–\$15 (scale-to-zero) | Best long-term after decoupling FAISS from local disk |

### Auth & Storage Status
- **Firebase Auth & Firestore**: Currently on Spark (free) tier in `clickworthy-app`; verify daily read/write quotas before scaling.
- **Google Drive OAuth (BYOS)**: Provider abstraction implemented; **NOT configured/validated** with production OAuth client credentials yet.

---

## 4. Remaining Blockers & Next Actions (Owner Approval Required)

1. **Branch Consolidation**: Approve either sequential merge (#2→#7) or single rollup PR (`feat/fix-guest-photo-authorization` → `main`).
2. **Pre-Staging Fixes**:
   - Fix `stopCameraTracks` declaration order in `gallery/[id]/page.tsx:166`.
   - Owner real-world test of Guest QR Portal (`/dashboard/events/[id]` → `/guest/[id]?token=...`) and Duo Search.
3. **Private Staging Setup**:
   - Choose hosting pair (recommended: **Vercel** frontend + **Render Standard + Persistent Disk** backend).
   - Authorize staging domain in Firebase Auth (`Authorized domains`).
   - Set environment secrets in hosting dashboards (rotate `JWT_SECRET_KEY` for staging).
4. **Future**: Configure Google Drive OAuth credentials, migrate FAISS/photos off local disk for horizontal scaling, and generate Android TWA APK once HTTPS staging URL is live.
