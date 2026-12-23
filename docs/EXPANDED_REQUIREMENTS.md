# Clickworthy by DTC — Expanded Business & Product Requirements

**Date**: 2026-12-24 00:37 IST  
**Author**: Antigravity (consolidated from owner & GPT requirements of 2026-12-23)  
**Status**: **Future Requirements Inventory** — These are documented target capabilities, *not* implemented in Phase 5.

---

## 1. Storage & Provider Abstraction
- **Photographer-owned Google Drive (BYOS)**: Connect via OAuth, store originals in photographer's Drive (partially prototyped; OAuth production validation pending).
- **Company-managed Google Drive**: Central storage option subject to Google commercial policy and technical validation.
- **Managed Object Storage (e.g., Cloudflare R2)**: Zero-egress cloud photo storage for managed plans.
- **Replaceable Provider Interfaces**: Keep storage, authentication, database, compute, and payment providers abstracted behind clean interfaces to avoid vendor lock-in.

## 2. Multi-Tenancy, Roles & SaaS Automation
- **Four User Roles** with strict tenant isolation:
  1. Super Admin (platform operator)
  2. Studio / Photographer Owner
  3. Event Staff / Assistant
  4. Event Guest
- **Automated Onboarding**: Photographer signup → subscription activation → isolated dashboard creation.
- **Quotas & Billing**:
  - Storage quotas with **concurrency-safe enforcement** (prevent race-condition over-uploads).
  - **Separate AI processing quotas** (photos indexed / face searches).
  - Budget monitoring, plan upgrade/downgrade, data migration, and emergency shutdown workflows.

## 3. Photographer & Guest Experience
- **Photographer Branding**: Custom portfolio URLs, studio branding, and private albums.
- **Configurable Guest Registration**: Optional PIN, email, phone, and OTP gates before/after selfie search.
- **Original-Quality Downloads**: Preserve full DSLR resolution with zero forced recompression (already working for local storage).
- **Responsive Design & Figma Review**: Mobile-first polish and design alignment.
- **Packaging**: PWA (existing baseline), Android TWA/Capacitor packaging (blocked on HTTPS domain), future iOS compatibility.

## 4. Analytics & Privacy Safeguards
- **In-App Analytics**: Photographer event analytics and Super Admin platform metrics.
- **External Analytics**: Google Analytics (GA4) and Microsoft Clarity integrated **only** with privacy safeguards (masking guest photos/PII/selfies, consent compliance, no tokens in URLs).
