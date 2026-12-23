# Clickworthy by DTC — Phase 6 Benchmark Results & Cloudflare Compatibility

**Date**: 2026-12-24 00:41 IST  
**Author**: Antigravity  
**Branch / Release Candidate**: `feat/fix-guest-photo-authorization` (`10734f9`, [PR #8](https://github.com/divyasomaiya/clickworthy-app/pull/8))  
**CI Status (`10734f9`)**: `push` run `51414985145` **`completed success`**; `pull_request` runs `51415044905` & `51415001080` were `in_progress` at check time.

---

## 1. Local AI & FAISS Benchmark Results (Measured)

**Environment**: 8 logical CPUs, Python `3.10.11`, Windows 10 (`10.0.19045-SP0`), isolated temp directory (real `faces.index` and `local_db.json` untouched).

### A. OpenCV YuNet + SFace Indexing (Synthetic 640×480 JPEG)
| Photos | Faces Detected | Total Time | Avg / Photo | Throughput | Python Traced Peak Heap* |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **100** | 100 | **7.305 s** | **73.05 ms** | **821.4 photos/min** | **1.07 MB** |

*\*`tracemalloc` measures Python allocations only — it excludes native C++ OpenCV/ONNX runtime RSS and decoded image buffers. For full-resolution 15 MB DSLR multi-face photos, **1–2 GB container RAM** is still recommended.*

### B. FAISS `IndexFlatL2` (128-dim) Scaling, Recovery & Concurrent Search (10 threads × 20 queries)
| Vectors | Add Time | Index Size | Map JSON Size | Restart Recovery | Search p50 | Search p95 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1,000** | 0.24 ms | 500.0 KB | 26.2 KB | 19.97 ms | 0.173 ms | 2.952 ms |
| **5,000** | 0.98 ms | 2,500.0 KB | 139.4 KB | 27.38 ms | 0.307 ms | 1.942 ms |
| **10,000** | 1.84 ms | 5,000.0 KB | 281.0 KB | 22.54 ms | 0.471 ms | 1.897 ms |

### Limitations & Pending Benchmarks
- Synthetic single-face 640×480 JPEGs are much smaller than 15–35 MB multi-face DSLR JPEGs (which take longer to decode and resize to 1920px).
- **Not yet executed**: Full 1,000 / 5,000 / 10,000 **real DSLR** end-to-end upload+index+RSS benchmarks.
- Single-process `faces.index` + `faces_map.json` is fast up to 10k+ vectors (~5 MB on disk), so **search latency is not a bottleneck** — disk durability and multi-worker concurrency are.

---

## 2. Docker & Cloudflare Compatibility Assessment

### Backend `Dockerfile` (`backend/Dockerfile`)
- Base image: `python:3.10-slim` with `libgl1-mesa-glx`, `libglib2.0-0`, `build-essential`, running `uvicorn app.main:app --host 0.0.0.0 --port 8000`.
- **Finding**: Ready for Docker deployment on Render, Railway, Cloud Run, or Oracle ARM; consider removing `build-essential` in production stage (or using multi-stage build) to shrink image size.

### Cloudflare Workers (Frontend) & Cloudflare Containers (Backend)
- **Workers (Next.js 16)**: Possible via OpenNext adapter, though Vercel remains lowest-friction for Next.js 16 App Router. Zero changes made to production architecture.
- **Containers (FastAPI + OpenCV + FAISS)**: Technically compatible with Docker image, **but** persistent disk support for `faces.index` and local uploads must be verified (or decoupled to Cloudflare R2 + external vector DB) before adopting.
- **Infrastructure Fit**:
  - **Best Free-First Private Testing**: **Oracle Always Free ARM** (up to 4 OCPU / 24 GB RAM + block volume, \$0) + **Cloudflare Tunnel & Access** (\$0 under 50 users).
  - **Best Managed Low-Ops Staging**: **Vercel** (frontend) + **Render Standard + Persistent Disk** (~\$25/mo, 2 GB RAM) + **Cloudflare R2** (10 GB free, \$0 egress).

---

## 3. Secure Cloudflare Tunnel + Access Private Testing Plan
1. Keep backend bound strictly to `127.0.0.1:8000` (and frontend to `localhost:3000`) — **zero open router/firewall ports**.
2. Install `cloudflared` and create a named outbound-only tunnel mapping `staging.your-domain` → `http://localhost:3000` and `api-staging.your-domain` → `http://127.0.0.1:8000`.
3. Protect both hostnames with a **Cloudflare Access** Zero Trust policy (free up to 50 users) allowing only explicitly invited email addresses via one-time PIN.
4. Add `staging.your-domain` to Firebase Auth `Authorized domains` before testing Google login and HTTPS mobile `getUserMedia` camera capture.

---

## 4. Remaining React Correctness Issues (16 Errors, 17 Warnings)
- **1× `react-hooks/set-state-in-effect`** in `frontend/src/app/gallery/[id]/page.tsx:171` (`void fetchAllPhotos()` inside `useEffect`).
- **1× `react-hooks/exhaustive-deps`** warning in `frontend/src/app/login/page.tsx:113`.
- **15× `@typescript-eslint/no-explicit-any`** (type safety only; defer mass refactor).
- **7× `@next/next/no-img-element`** (intentional for authenticated `blob:` URLs) & **9× unused vars**.
