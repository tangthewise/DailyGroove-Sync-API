# Study Log

Tracks progress through the study material that feeds each stage of [`SECURITY-JOURNEY.md`](SECURITY-JOURNEY.md).
Tick an item when it's done, add the date, and note anything worth carrying into the stage entry.

Format: `- [x] YYYY-MM-DD — Title — notes`

## To do (carried over)

Study for stages that are already built but whose reading isn't finished. Clear an item here when its
box below is ticked.

- [ ] Gate — background reading (2 items, see [Gate section](#gate--secrets-hygiene-stage-built-reading-outstanding))

## Current focus: Stage 1 — Threat model

Path: [Threat Modeling Security Fundamentals](https://learn.microsoft.com/training/paths/tm-threat-modeling-fundamentals/)

- [x] by 2026-12-01 — [Introduction to threat modeling](https://learn.microsoft.com/training/modules/tm-introduction-to-threat-modeling/)
- [x] by 2026-12-01 — [Create a threat model using data-flow diagram elements](https://learn.microsoft.com/training/modules/tm-create-a-threat-model-using-foundational-data-flow-diagram-elements/)
- [x] by 2026-12-01 — [Provide context with the right depth layer](https://learn.microsoft.com/training/modules/tm-provide-context-with-the-right-depth-layer/)
- [x] by 2026-12-01 — [Approach your data-flow diagram with the right threat model focus](https://learn.microsoft.com/training/modules/tm-approach-your-data-flow-diagram-with-the-right-threat-model-focus/)
- [ ] [Use a framework to identify threats and find ways to reduce or eliminate risk](https://learn.microsoft.com/training/modules/tm-use-a-framework-to-identify-threats-and-find-ways-to-reduce-or-eliminate-risk/)
- [ ] [Prioritize your issues and apply security controls](https://learn.microsoft.com/training/modules/tm-prioritize-your-issues-and-apply-security-controls/)
- [ ] [Use recommended tools to create a data-flow diagram](https://learn.microsoft.com/training/modules/tm-use-recommended-tools-to-create-a-data-flow-diagram/)

Alongside the path (read before module 5, so STRIDE has concrete API threats to match):

- [x] 2026-12-01 — [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [x] 2026-12-01 — [PortSwigger: API testing → OWASP Top 10 alignment](https://portswigger.net/web-security/api-testing/top-10-api-vulnerabilities)

**Stage 1 outputs** (go into the Stage 1 journey entry, ideally as `docs/threat-model/`):
- [ ] Data-flow diagram of the sync API (client, API, Azure SQL, trust boundaries)
- [ ] STRIDE threat list per element
- [ ] Prioritised threats mapped to Stages 2–9

## Gate — Secrets hygiene (stage built, reading outstanding)

- [ ] [Best practices for protecting secrets](https://learn.microsoft.com/azure/security/fundamentals/secrets-best-practices)
- [ ] [Safe storage of app secrets in development](https://learn.microsoft.com/aspnet/core/security/app-secrets)

## PortSwigger Web Security Academy

Add topics here as they're worked through, with the lab count solved, e.g.
`- [x] 2026-12-10 — Access control — 8/13 labs`
