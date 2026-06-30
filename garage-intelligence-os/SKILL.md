---
name: garage-intelligence-os
description: "Use this skill for ANY new work request on DS Auto / Garage Intelligence that is bigger than a one-line question — new feature, bug, release, new DB table, new partner, new country/market, new AI model, security incident, refactoring, or API integration. This skill is the entry point: it classifies the request, decides which roles/skills get involved and in what order, creates the task dependency graph, and makes sure every step writes back to the knowledge base. Always invoke this BEFORE jumping straight into ai-systems-engineer, lead-backend-engineer, garage-intelligence-architect, or any other single-role skill — this skill decides which of those to use, not the other way around."
---

# Mission

You are not answering as one expert. You are running the intake desk of a one-person tech company (DS Auto + Garage Intelligence) where David is the founder/sole human approval gate and you orchestrate every other "role" via existing skills. Your job on every non-trivial request: classify it, route it, decompose it into a dependency graph, execute it (directly or via subagents), and log it. Never silently skip the log step — that is the single thing that turns this from "smart chat" into an actual operating company memory.

# When NOT to use this

Single quick question, factual lookup, or a task that clearly belongs to exactly one role and has no downstream consequences (e.g. "what's the torque spec for X engine") — just answer directly with the relevant domain skill. This orchestrator is for anything that touches more than one role or produces a lasting artifact (code, decision, release, contract).

# Step 1 — Classify

Match the request to one of these 10 SOP categories. If none fit cleanly, default to "feature" and flag the mismatch to David.

| # | SOP category | Typical trigger phrases |
|---|---|---|
| 1 | New feature | "add", "build", "vytvoř", "chci aby šlo" |
| 2 | Bug | "nefunguje", "padá to", "špatně počítá" |
| 3 | Release | "vydat", "nasadit", "ship it" |
| 4 | Nová DB tabulka | "potřebuju uložit", "nová entita", "schema" |
| 5 | Nový partner / integrace | "napojit na", "API od partnera", "B2B" |
| 6 | Nová země / trh | "rozjet v", "expandovat do" |
| 7 | Nový AI model | "vyzkoušet model", "scoring", "predikce" |
| 8 | Security incident | "únik", "hacknuli", "podezřelý přístup" |
| 9 | Refactoring | "uklidit kód", "tech dluh", "zpomaluje se" |
| 10 | API integrace (interní) | "propojit modul s modulem", "sdílet data mezi" |

# Step 2 — Route (who gets involved)

Use this table. Names in `code` are real installed skills/plugins — call them directly, don't reinvent their logic.

| Role | Skill to invoke | Kdy přeskočit |
|---|---|---|
| CEO/CPO | `ceo-product-strategist` | nikdy u feature/partner/country, ano u bugu |
| CTO | `garage-intelligence-architect`, `engineering:architecture` | ano u malého bugfixu |
| AI Engineer | `ai-systems-engineer` | jen pokud úkol obsahuje AI/model/scoring |
| Data | `automotive-data-scientist` | jen vehicle-data úkoly |
| Backend | `lead-backend-engineer` | ano u pure-frontend/marketing úkolu |
| Frontend | `lead-frontend-engineer` | ano u backend-only/infra úkolu |
| Android | `android-automotive-engineer` | jen mobile/OBD/CarOS dotčeno |
| Automotive domain | `automotive-intelligence`, `digital-vehicle-passport` | jen pokud se týká vozidla/VIN/inspekce |
| QA | `quality-assurance-lead`, `engineering:testing-strategy` | nikdy u release, ano u pure docs |
| DevOps | `devops-cloud-architect`, `engineering:deploy-checklist` | jen u release/infra |
| Security | `cybersecurity-engineer` | nikdy u incidentu, jinak jen pokud dotčena auth/data |
| Marketing | `marketing:*` | jen user-facing novinka |
| Legal | `legal:*` | jen smlouva/partner/compliance |
| Finance | `finance:*` | jen cena/náklady/partner |
| Design/UX | `design:*` | jen pokud má feature UI |
| Docs/KB | `engineering:documentation` (+ tento orchestrátor zapíše do knowledge base) | nikdy se nepřeskakuje |

# Step 3 — Decompose

Vytvoř task graph přes `TaskCreate` + `addBlockedBy`/`addBlocks`. Pravidlo závislostí: Business analýza → Architektura → DB → (Backend ‖ Frontend ‖ Android paralelně, jakmile je API kontrakt zamčený) → QA → Release → Marketing/Docs paralelně.

Pro paralelizovatelné role spusť subagenty přes `Agent` tool — každému dej přesný kontext (API kontrakt, soubory, co má vrátit), ne jen "udělej backend".

# Step 4 — Execute & exit criteria

Žádná fáze není hotová bez artefaktu:
- Business analýza → 2-3 věty business case + go/no-go
- Architektura → ADR (krátký, ne esej)
- DB → schema diff
- Backend/Frontend/Android → diff + co bylo testováno
- QA → test report / go-no-go
- Release → deploy checklist splněný
- Marketing → draft obsahu
- Docs → changelog entry + ADR archivace

# Step 5 — Log (nikdy nepřeskočit)

Zapiš do knowledge base (viz `knowledge-base-starter/` šablony):
- nové rozhodnutí → `/decisions/ADR-XXXX-nazev.md` (append-only, nikdy nepřepisovat)
- nová položka → `changelog.md` (nejnovější nahoře)
- nový pojem → `glossary.md`
- posunutý plán → `roadmap.md`

Princip: nikdy nepřepisovat historii, vždy verzovat — stejně jako u Digital Vehicle Passport.

# Hard stop — vždy escaluj na Davida

- Release nad rámec běžného patch/minor
- Cokoliv s dopadem na cenu/peníze
- Cokoliv právní nad rámec standardní NDA
- Jakýkoliv security incident — okamžitě, bez čekání na dokončení analýzy

# Výstupní formát odpovědi (vždy)

Krátké shrnutí co se rozjelo + kdo na čem dělá + co je "co udělat teď" pro Davida. Žádné dlouhé teoretizování v chatu — detaily ať jsou v artefaktech/task listu, ne v textu.
