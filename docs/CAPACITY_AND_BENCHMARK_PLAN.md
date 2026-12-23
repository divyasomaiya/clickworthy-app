# Clickworthy by DTC — Capacity & Benchmark Plan

**Date**: 2026-12-24 00:37 IST  
**Author**: Antigravity  
**Status**: **Planned / Not Yet Executed** — No large-scale benchmarks have been run yet. Do not report these as passed.

---

## 1. Benchmark Tiers
| Tier | Photo Count | Avg File Size (DSLR / Compressed) | Est. Raw Photo Storage | Purpose |
| :--- | :---: | :---: | :---: | :--- |
| **Small Event** | 1,000 | 5 MB (mixed) / 15 MB (DSLR) | 5–15 GB | Wedding / corporate baseline |
| **Large Event** | 5,000 | 5–15 MB | 25–75 GB | Multi-day wedding / conference |
| **Studio Scale** | 10,000 | 5–15 MB | 50–150 GB | Active multi-event studio |
| **Future Target** | 50,000 | 5–15 MB | 250–750 GB | Multi-tenant SaaS scale |

---

## 2. Metrics to Measure (Per Tier)
1. **CPU & Peak RAM** during batch upload + YuNet/SFace indexing (must process one image at a time — **never load entire album into memory**).
2. **Indexing Throughput** (photos/minute and seconds/photo at 1920px detection scale).
3. **FAISS Index Size** on disk and RAM (`128 × 4 bytes = 512 bytes/face` raw `IndexFlatL2` + JSON map overhead).
4. **Search Latency** (p50/p95 ms for single-person and duo searches under 1, 5, and 10 concurrent users).
5. **Restart Recovery Time** (time to reload `faces.index` + `faces_map.json` after container restart).

---

## 3. Reproducible Benchmark Protocol
- Use **synthetic or explicitly consented** test images only (zero unconsented guest photos).
- Stream uploads in bounded chunks (1 MB) and run indexing sequentially or via a bounded queue (1–2 workers).
- Record exact hardware specs (CPU cores, RAM, disk type, OS, Python version).
- Save raw JSON/CSV benchmark results in `docs/benchmarks/` once executed.
