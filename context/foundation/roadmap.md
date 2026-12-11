---
project: "Dziennik treningów"
version: 1
status: draft
created: 2026-12-11
updated: 2026-12-11
prd_version: 1
main_goal: low-complexity
top_blocker: none
---

# Roadmap: Dziennik treningów

> Powstała z `context/foundation/prd.md` (v1).

## At a glance

| ID   | Change ID    | Outcome (user can …) | Prerequisites | PRD refs | Status |
| ---- | ------------ | -------------------- | ------------- | -------- | ------ |
| S-01 | lista-treningow | Ania widzi listę swoich treningów | — | US-01 | done |
| S-02 | wpis-treningu | Ania dopisuje trening z datą, rodzajem i liczbą minut | — | US-01 | ready |

## Baseline

- **Frontend:** present — strona `/` z listą treningów w `src/index.js`.
- **Deploy / infra:** present — Cloudflare Workers, wersja bez włączenia i włączenie z GitHub Actions (`## Wdrożenie` w `CLAUDE.md`).

## Slices

### S-01: Lista treningów

- **Outcome:** Ania widzi listę swoich treningów
- **Change ID:** lista-treningow
- **PRD refs:** US-01, FR-001
- **Prerequisites:** —
- **Parallel with:** —
- **Blockers:** —
- **Unknowns:** —
- **Risk:** zrobione
- **Status:** done
- **Potrzebuje:** nic

### S-02: Wpis treningu

- **Outcome:** Ania dopisuje trening z datą, rodzajem i liczbą minut
- **Change ID:** wpis-treningu
- **PRD refs:** US-01, FR-001
- **Prerequisites:** —
- **Parallel with:** —
- **Blockers:** —
- **Unknowns:** —
- **Risk:** formularz na stronie; zapis w pamięci Workera do końca sesji, bez bazy
- **Status:** ready
- **Potrzebuje:** nic
