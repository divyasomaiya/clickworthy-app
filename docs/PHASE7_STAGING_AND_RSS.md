# Clickworthy by DTC — Phase 7: Private HTTPS Staging & Real Resource Measurements

**Date**: 2026-12-24 00:44 IST  
**Author**: Antigravity  
**Branch**: `feat/fix-guest-photo-authorization` (base verified at `0943d48`, [PR #8](https://github.com/divyasomaiya/clickworthy-app/pull/8))

---

## 1. Environment & Tooling Check (Read-Only)
| Tool / Access | Status | Impact |
| :--- | :---: | :--- |
| **Cloudflare Account / DNS** | **Not accessible** | No Cloudflare API token/MCP configured; existing DTC domains not inspected |
| **`cloudflared` CLI** | **Not installed** | Tunnel cannot be launched automatically from this session |
| **Docker** | **Not installed** | Local Docker image build/runtime test could not be executed |
| **`psutil`** | **Not installed** | Used Win32 `psapi.GetProcessMemoryInfo` (`ctypes`) for exact native RSS |

---

## 2. True Native Process RSS & 12 MP Multi-Face Benchmark (Measured)

**Hardware**: 8 logical CPUs, Python `3.10.11`, Windows 10 (`10.0.19045-SP0`).

### A. Native Process Memory (WorkingSetSize / PeakWorkingSetSize)
| Stage | Current RSS (MB) | Peak RSS (MB) |
| :--- | :---: | :---: |
| Idle Python process | **40.8 MB** | 40.8 MB |
| After loading OpenCV YuNet + SFace ONNX | **106.1 MB** | 180.3 MB |
| After 12 MP (4000×3000) image decode & inference | **283.4 MB** | **383.4 MB** |
| After FAISS 10,000-vector `IndexFlatL2` + search | **293.7 MB** | **383.4 MB** |

*Conclusion: A 512 MB free container leaves almost zero headroom once FastAPI, Firebase Admin SDK, and concurrent uploads are added. **1–2 GB RAM** is recommended for reliable private staging.*

### B. Photographs Processed vs. Mathematical Vectors Searched
| Metric | Workload | Wall Time | CPU Time | Throughput / Latency |
| :--- | :--- | :---: | :---: | :---: |
| **Photographs Processed** | 25 × 4000×3000 (12 MP) synthetic JPEGs, 3 faces each (75 faces total) | 12.017 s | 48.875 s | **480.7 ms/photo** (**124.8 photos/min**) |
| **Vectors Searched** | 10,000 × 128-dim FAISS `IndexFlatL2`, 10 threads × 25 queries (250 total) | — | — | **p50 0.866 ms / p95 9.137 ms** |

*Limitations: Real multi-face 15–35 MB DSLR JPEGs (JPEG entropy + varied skin/lighting) will be somewhat heavier than synthetic JPEGs. Full 1,000 / 5,000 / 10,000 real-DSLR indexing runs remain pending.*

---

## 3. Exact Steps to Open Private Clickworthy on Your Mobile Phone (HTTPS)

1. **Choose two isolated staging hostnames** (separate from all other DTC apps):
   - Frontend: `clickworthy-staging.<your-domain>`
   - Backend API: `clickworthy-api-staging.<your-domain>`
2. **Install `cloudflared` on your Windows machine** and authenticate:
   - `winget install Cloudflare.cloudflared`
   - `cloudflared tunnel login`
   - `cloudflared tunnel create clickworthy-staging`
3. **Configure outbound-only tunnel routing** (`~/.cloudflared/config.yml`):
   - Route `clickworthy-staging.<your-domain>` → `http://localhost:3000`
   - Route `clickworthy-api-staging.<your-domain>` → `http://127.0.0.1:8000`
   - Keep both services bound to localhost — **zero open router ports**.
4. **Lock down with Cloudflare Access (Zero Trust Free — up to 50 users)**:
   - Create an Access Application for both staging hostnames.
   - Allow only your invited email address(es) via One-Time PIN.
5. **Update Firebase Auth Authorized Domains** *(owner approval required)*:
   - Firebase Console → `clickworthy-app` → Authentication → Settings → Authorized domains → add `clickworthy-staging.<your-domain>`.
6. **Set Frontend Staging Env Var**:
   - In `frontend/.env.local` (or staging env), set `NEXT_PUBLIC_API_URL=https://clickworthy-api-staging.<your-domain>` and restart Next.js.
   - Generated guest QR links automatically use `window.location.origin` (`https://clickworthy-staging.<your-domain>`), enabling mobile HTTPS `getUserMedia` camera capture.
7. **Open on mobile**: Visit `https://clickworthy-staging.<your-domain>`, sign in via Cloudflare Access PIN, then test Google login, Event QR generation, and Guest Portal on your phone.
