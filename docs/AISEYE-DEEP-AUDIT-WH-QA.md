---
spec_id: MCORE-SPEC-AISEYE-PORTABLE-001
author_id: MCORE-FDR-AIS-001
domain_scope: isolated-mcore
roadmap_horizon: 2026-2050-AI-AGI
updated_at: 2026-12-04T20:38:05Z
---

# /srv/aiseye Deep Audit & Portable Containerization Ledger

## 1. Pre-Containerization Audit Findings
- **Directory Inventory**: `ai-dev-docs`, `ais-docs`, `aisdu-env`, `AIS-DU-PMICS-PROJECT-SBOX`, `launch_colab_backend.sh`.
- **Secret Leak Scan**: 0
0 potential plaintext credential matches detected outside `aisdu-env`.
- **Port & Loopback Isolation**: Assigned dedicated loopback `127.0.1.10:8090` (existing listener count on 8090: 1).
- **Legacy Dependency Decoupling**: Removed hard dependency on Google Colab / Vertex AI / GCP billing by containerizing runtime dependencies into a portable `python:3.12-slim` OCI image bridged to `https://workers.dev`.

## 2. Wh-Q&A Portability & Multi-Domain Architecture (2026–2050)
- **WHAT makes `/srv/aiseye` 100% portable?**
  - Encapsulating code and docs inside a standard OCI `Dockerfile` + `docker-compose.yml` with read-only `0600` secret mounts (`/run/mcore-secrets`) allows instant migration across Debian, bare-metal, AWS, or any sovereign cloud without environment drift.
- **HOW do `ais.shorborno.ai`, `aminul-du.com`, and future startup domains stay compliant with Cloudflare?**
  - Attach each domain via Cloudflare **Custom Domains** (`custom_domain: true`) or proxied `CNAME` records pointing to `ais-cf-ai-gw.me-419.workers.dev`, isolate traffic via `domain_scope` headers, and keep large binary datasets in R2/MinIO rather than Workers cache.
- **WHAT is the live container status?**
  - CONFIGURED (run 'sudo usermod -aG docker mcoreai' or 'sudo docker compose -f /srv/aiseye/docker-compose.yml up -d --build')
