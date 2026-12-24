---
title: Health Vietnam
makers:
  - name: Health Vietnam Team
url: https://healthvietnam.com/en/
github: https://github.com/healthvietnam/healthvietnam.com
builtWith:
  - Astro
  - Cloudflare Workers
  - TypeScript
  - Model Context Protocol
featured: false
summary: Evidence-based multilingual health directory with 60 browser-private clinical calculators, 52 health quizzes, 5 Agent Skills, and a 12-tool zero-auth Remote MCP.
date: 2026-12-24
---

Health Vietnam (`v1.2.0`) is an open multilingual health reference directory built on Astro and Cloudflare Workers, paired with a public skills and Model Context Protocol repository (`CC-BY-4.0` for skills, schemas, and docs).

- **60 browser-private clinical calculators (`60/60` via MCP & JSON API):** Deterministic scoring across 9 clinical domains (WHO Asia-Pacific & international guidelines, AHA PREVENT 2024 CVD risk, CKD-EPI 2021 eGFR, FIB-4/FLI, Sampson-NIH 2020 lipids, GLP-1 nutrition, pediatric dosing) supporting SI and US units, documented at the public [Methodology Center](https://healthvietnam.com/en/tools/methodology).
- **52 interactive health quizzes:** Evidence-based assessments spanning 28 medical specialties (Zero-PHI deterministic client engines), inspectable via [Quizzes Methodology](https://healthvietnam.com/en/quizzes/methodology) and MCP `get_health_quiz_methodology`.
- **Zero-auth Remote MCP (`https://healthvietnam.com/mcp`):** Streamable HTTP endpoint exposing 12 read-only tools covering calculator execution, quiz and clinical methodologies, medical search/knowledge graph, and 134,700+ Vietnam medical & BHYT facilities (use a custom `User-Agent` header when querying via CLI), plus OpenAPI `v1.3.0` and A2A Agent Card `v1.2.0`.
- **5 installable Agent Skills (`SKILL.md`):** Install with `npx skills add healthvietnam/healthvietnam.com` across 15 locales (8 live editions + 7 gateways). Educational reference only — Zero-PHI.
