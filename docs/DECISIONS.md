# Product-owner decision log

All entries R unless marked otherwise; no acceptance implied. See ADRs for trade-offs. Status of every decision: **proposed**.

| ID | Proposal | Owner decision / blocker |
|---|---|---|
| D01 | Adults filling English-language job, education and registration forms; desktop Chrome; top-frame conventional controls only | O: audience/regions/languages and service terms |
| D02 | Allow non-sensitive name/contact, education/work/skills, user-defined low-risk text only; ambiguous/sensitive fields manual | O: detailed classification and legitimate use policies |
| D03 | PDF text, DOCX, TXT; max 5 MiB/file, 20 pages PDF, 1 MiB extracted text, 20 files/account (A, stricter limits may be needed); OCR off; encrypted or malformed files rejected | O: parser sandbox and budgets |
| D04 | Candidate → verified/rejected; conflict blocks all alternatives; edits require explicit confirmation; expiration optional, never model-decided | O: validity and correction history |
| D05 | User-triggered scan; per-field approval; origin only; volatile labels/proposals by default; expire sessions after 24h (R) | O: retention and audit detail |
| D06 | MCP read/draft only, least privilege `profile:read`, `facts:search`, `evidence:search`, `forms:draft` | O: proven OAuth scope and audience enforcement |
| D07 | Local processing means on-user-device companion; hosted vault/network are distinct. No automatic private AI fallback; unpaid Gemini personal data denied | O: approve companion and provider-specific processing/consent |
| D08 | 30-day operational metadata maximum; immediate access revocation on delete; asynchronous hard deletion target 7 days; backups may outlive this under approved schedule | O: legal review, user-visible retention and verified backup deletion; release blocker |
| D09 | Free prototype only, $0 approved budget, no payment setup; manual-only on quota/outage | O: operating owner, alerts and spending controls |
| D10 | A release requires all threat, RLS, browser, deletion, accessibility, independent security and owner gates, not just happy-path | O: approve exact metrics and human reviewers |
| D11 | Hosted OCR/background processing deferred until sandbox and durable execution fit free resources; manual-only when unavailable | O: device ergonomics and minimum hardware |
| D12 | Keep existing tree/history. After approval, request an Arena session on the agreed greenfield branch; issue branches/PRs are created only within the platform's allowed branch workflow | O: repository maintainer enables branch protections and branch/session coordination |

Decision owner is the product owner; engineering lead records evidence/ADR revisions. Consent for hosted storage is not consent for cloud AI or third-party client access. Refusal of one must not grant another.
