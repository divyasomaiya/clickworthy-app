# Clickworthy by DTC — Cloudflare-First Infrastructure & Hosting Evaluation

**Date**: 2026-12-24 00:37 IST  
**Author**: Antigravity  
**Status**: Evaluation Only — No paid plans activated, no billable resources created.  
**Note on Cloudflare Account Access**: Direct Cloudflare account inspection was **not performed** in this environment (no Cloudflare API token/MCP configured). Account-level existing usage is marked **Unverified**.

---

## 1. Plain-Language Guide to Cloudflare Services

| Service | What It Does (Plain Language) | Where Clickworthy Uses It | When Needed | Free-Tier Limits (Verify Current Pricing) | Paid Pricing Estimate | Upgrade / Downgrade & Residual Billing Risk |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DNS & SSL** | Phonebook for your domain + automatic HTTPS padlock | Custom domain routing (`app.clickworthy...`, `api.clickworthy...`) | First private staging with custom domain | Free plan includes DNS + Universal SSL | \$0 (Free) | Free forever; zero cancellation risk |
| **R2 (Object Storage)** | Cloud hard drive for storing event photos with **zero download (egress) fees** | Managed event photo storage (replaces local disk) | Before multi-event staging or production | 10 GB storage/mo, 1M Class A ops, 10M Class B ops, \$0 egress | \$0.015/GB/mo beyond 10 GB | Pay-as-you-go; **residual risk**: stored photos keep billing until deleted |
| **Workers** | Tiny fast programs running globally at the edge | Next.js edge frontend (via OpenNext adapter) or lightweight API proxy/auth gate | Optional alternative to Vercel | 100k requests/day | \$5/mo Workers Paid (10M reqs/mo) | Easy toggle; low residual risk |
| **Queues** | Digital waiting line so heavy tasks don't crash the website | Queueing background DSLR face-indexing jobs | At 1,000+ photo bursts | Included in Workers Paid (not free tier) | Workers Paid \$5/mo + op charges | Stop consumers & delete queues on downgrade |
| **Containers** | Runs full Docker apps (like Python FastAPI + OpenCV) inside Cloudflare | Future Python AI backend hosting | When GA / pricing matches needs | Check current beta/GA limits | Usage-based CPU/RAM/disk | Verify persistent disk support for FAISS before adopting |
| **Tunnel** | Secure private bridge from your own laptop/server to the internet without opening router ports | Free private staging demos from a local/Oracle server | Private staging testing | Free (Zero Trust Free tier) | \$0 | Instant stop by killing `cloudflared` daemon |
| **Access (Zero Trust)** | Login gate in front of staging URLs so only invited testers can open them | Protecting private staging dashboard before public launch | Private staging | Free up to 50 users | \$7/user/mo above 50 | Remove policies anytime; \$0 under 50 users |

---

## 2. Hosting Comparison (Preserve Firebase Auth, Firestore, Next.js, FastAPI, OpenCV YuNet/SFace, FAISS)

| Platform | Role | Free-First Option | Commercial Use | Persistent Disk / FAISS | Est. Monthly Cost | Pros & Cons |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Vercel** | Frontend (Next.js 16) | Hobby \$0 (non-commercial) | Pro \$20/seat/mo | N/A (stateless frontend) | \$0 (staging) / \$20 (prod) | Native Next.js 16 support, fastest deploys |
| **Cloudflare Pages/Workers + R2** | Frontend + Photo Storage | \$0 free tier | Allowed | R2 for photos (\$0 egress) | \$0–\$5 + R2 | Lowest egress cost; check Next.js 16 OpenNext compatibility |
| **Oracle Always Free (ARM)** | Backend (FastAPI + AI) | Up to 4 OCPU / 24 GB RAM Always Free | Allowed (check TOS) | Yes (up to 200 GB block volume) | \$0 | Huge free RAM for OpenCV/FAISS; requires self-managed Linux/Docker/updates |
| **Render** | Backend (FastAPI + AI) | Free sleeps (512 MB RAM — too small for AI) | Allowed | Persistent Disk (\$0.25/GB/mo) | ~\$25/mo (`Standard` 2 GB) + disk | Easy managed Docker + TLS; residual disk billing until deleted |
| **Railway** | Backend (FastAPI + AI) | Trial credits only | Allowed | Persistent Volume | ~\$10–\$20/mo | Simple Docker deploy; pay-as-you-go memory billing |
| **Google Cloud Run** | Backend (FastAPI + AI) | Free monthly CPU/req quota | Allowed | Ephemeral only (needs GCS/R2/Qdrant) | \$0–\$15/mo (scale-to-zero) | Best long-term autoscaling once FAISS is decoupled from local disk |

---

## 3. Recommended Free-First Path
1. **Immediate Private Staging (Lowest Cost — \$0/mo)**:
   - **Frontend**: Vercel Hobby (private non-commercial test) or Cloudflare DNS + SSL.
   - **Photos**: Cloudflare R2 (10 GB free, \$0 egress) once `StorageProvider` adds an `R2StorageProvider`.
   - **Backend**: Either **Oracle Always Free** (if eligible & willing to manage Docker + Cloudflare Tunnel/Access) **or** **Render Standard + Persistent Disk** (~\$25/mo) for zero-ops managed hosting.
2. **Production Scaling Path**:
   - Keep **Firebase Auth + Firestore** initially; abstract behind interfaces so auth/DB can be replaced later if quotas/costs require it.
   - Move **FAISS index persistence** out of single-instance local disk before enabling multi-instance autoscaling.
