# Garage Intelligence OS — architektura

Verze 1.0 | 30.6.2026 | Pro: David Stodůlka / DS Auto + Garage Intelligence

---

## TL;DR — než budeš číst dál

- Co máš: 19+ "rolí" jako Claude Skills. Tohle je **vrstva exekuce**. Hotovo, funguje.
- Co ti chybí: **orchestrátor** (kdo rozhoduje, co se má stát), **knowledge base** (firemní paměť mimo jednu konverzaci) a **routing tabulka** (úkol → role → SOP). Tohle jsou ty 3 vrstvy OS.
- Plně autonomní "AI firma bez člověka" dnes nejede — ne technicky nemožné, ale zbytečně rizikové a drahé. Reálný cíl: **jednočlenná firma s AI orchestrátorem**, kde ty jsi jediný schvalovací gate (peníze, release, právo, bezpečnost). Claude dělá zbytek.
- Co dostaneš v této dodávce: architektura (tento doc) + funkční orchestrátor skill + startovní knowledge base (šablony SOP, ADR, changelog, glossary), který si nahraješ do sdílené složky / gitu a používáš od zítra.

---

## 1. Diagnóza zadání z ChatGPT

Zadání bylo směrem správně (event-driven, SOP, knowledge base, orchestrátor), ale chybělo mu propojení s tím, co už fakticky existuje, a chybělo přiznání limitů:

| Problém v původním zadání | Oprava |
|---|---|
| Implikuje, že je potřeba postavit firmu "od nuly" | Máš 80 % exekuční vrstvy hotové (vlastní skilly + marketplace plugin skilly: engineering, product-management, design, marketing, finance, legal, operations). Chybí orchestrace, ne role. |
| Žádné rozlišení "co Claude umí dnes" vs. "co je sci-fi" | Plně autonomní event bus běžící 24/7 bez člověka = real infra projekt (Cloudflare Workers/Queues), ne prompt. Rozlišeno níž. |
| SOP měl vznikat "od nuly" | Anthropic engineering-plugin skilly (architecture/ADR, system-design, code-review, debug, incident-response, testing-strategy, deploy-checklist, tech-debt) jsou hotové SOP kroky — jen je potřeba je zapojit do routing tabulky. |
| Žádný mechanismus paměti mezi konverzacemi | Bez perzistentní knowledge base (soubor/repo) každá nová session "zapomíná" rozhodnutí. Řešeno v sekci 5. |

---

## 2. Tři vrstvy systému

```
┌─────────────────────────────────────────────────────────┐
│ VRSTVA 3 — EXEKUCE (existující skilly = "oddělení")      │
│ Backend, Frontend, Android, AI, Data, QA, DevOps,         │
│ Security, Marketing, Legal, Finance, Design, Automotive   │
└─────────────────────────────────────────────────────────┘
                          ▲ volá / routuje
┌─────────────────────────────────────────────────────────┐
│ VRSTVA 2 — ORCHESTRÁTOR (nový — garage-intelligence-os)   │
│ Intake → Klasifikace → Routing → Dekompozice → Spuštění   │
│ → Exit criteria → Log do knowledge base                   │
└─────────────────────────────────────────────────────────┘
                          ▲ čte / zapisuje
┌─────────────────────────────────────────────────────────┐
│ VRSTVA 1 — KNOWLEDGE BASE (perzistentní firemní mozek)    │
│ ADR, SOP, standardy, changelog, glossary, roadmap,         │
│ lessons-learned — soubor/repo, přežívá mezi sessions       │
└─────────────────────────────────────────────────────────┘
```

Princip: vrstva 1 je jediná věc, která musí "přežít" mezi konverzacemi. Vrstva 2 je logika, kterou spustíš v kterékoli Claude/Cowork session, pokud má přístup ke vrstvě 1. Vrstva 3 jsou nástroje, které orchestrátor volá.

---

## 3. Organizační struktura — role → skill → pravomoc

| Role | Skill (skutečný název) | Vstup | Výstup | Rozhodovací pravomoc | Escalace |
|---|---|---|---|---|---|
| CEO/CPO | `ceo-product-strategist`, `product-management:*` | nápad, požadavek | priorita, business case, roadmap rozhodnutí | Co se staví, v jakém pořadí | Peníze nad rámec — David |
| CTO/Architekt | `garage-intelligence-architect`, `engineering:architecture`, `engineering:system-design` | feature/problém | ADR, architektura, API kontrakt | Tech. řešení, DB schema | Breaking change — David |
| Chief AI Officer | `ai-systems-engineer` | AI úkol | pipeline, model výběr, eval | Volba modelu/promptu | Nový externí AI vendor — David |
| Data | `automotive-data-scientist` | vozidlová data | scoring model, predikce | Metodika scoringu | — |
| Backend | `lead-backend-engineer` | API kontrakt | endpoint, migrace, testy | Implementace | Schema change → CTO |
| Frontend | `lead-frontend-engineer` | API kontrakt, design | UI, komponenty | Implementace | — |
| Android/CarOS | `android-automotive-engineer` | API kontrakt | APK, OBD integrace | Implementace | — |
| QA | `quality-assurance-lead`, `engineering:testing-strategy`, `engineering:code-review` | hotová feature | test report, go/no-go | Blokace release | — |
| DevOps | `devops-cloud-architect`, `engineering:deploy-checklist`, `engineering:incident-response` | release kandidát | nasazení, monitoring | Kdy a jak se nasadí | Rollback rozhodnutí > 1h výpadku → David |
| Security | `cybersecurity-engineer`, `twilio-developer-kit:*-security-*` (pokud relevantní) | feature/incident | risk assessment | Blokace při kritickém riziku | Vždy → David při incidentu |
| Automotive domain | `automotive-intelligence`, `digital-vehicle-passport` | vozidlo/VIN/inspekce | risk klasifikace, DVP záznam | Technické hodnocení vozu | — |
| Marketing | `marketing:*` | feature/release | obsah, kampaň | Co se komunikuje | Cena/positioning → David |
| Legal | `legal:*` | smlouva/compliance | risk assessment, draft | Standardní NDA/smlouvy | Cokoliv nestandardní → David |
| Finance | `finance:*` | náklady/cena | P&L dopad, forecast | — | Cenotvorba → David |
| Design/UX | `design:*` | feature | mockup, copy | UI rozhodnutí | — |
| Dokumentace/KB | `engineering:documentation` + orchestrátor | dokončená práce | docs, changelog, ADR archiv | — | — |

David = jediný uzel s pravomocí: peníze, release nad scope, právo, bezpečnostní incident, cenotvorba. Všechno ostatní může orchestrátor rozjet bez čekání na schválení každého kroku.

---

## 4. Orchestrátor — jak skutečně pracuje (workflow engine)

Orchestrátor (skill `garage-intelligence-os`, viz dodaný soubor) běží podle fixního **intake protokolu** při každém vstupním požadavku:

1. **Klasifikace** — požadavek se zařadí do jedné z 10 SOP kategorií (feature / bug / release / nová DB tabulka / nový partner / nová země / AI model / security incident / refactoring / API integrace). Pokud nesedí žádná → CEO skill rozhodne ad-hoc.
2. **Routing** — podle tabulky v sekci 3 se vybere, které role/skilly se zapojí a v jakém pořadí (sériově vs. paralelně).
3. **Dekompozice** — úkol se rozpadne na podúkoly přes `TaskCreate` s `addBlockedBy`/`addBlocks`, takže závislosti (DB schema musí být hotová před backendem) jsou explicitní a viditelné.
4. **Exekuce** — pro každý podúkol se buď přímo aplikuje příslušný skill v rámci konverzace, nebo se vyčlení subagent (`Agent` tool) s danou rolí — paralelně, kde to SOP povoluje.
5. **Exit criteria** — žádná fáze se nepovažuje za hotovou bez konkrétního artefaktu (ADR, testovací report, changelog entry). Bez artefaktu = fáze neproběhla.
6. **Log** — každý dokončený krok se zapíše do knowledge base (sekce 5). Tohle je krok, který se v praxi nejčastěji vynechává — a je to ten nejdůležitější pro dlouhodobou škálovatelnost.

Reálný příklad — "Přidej OCR pro faktury":

```
Intake → klasifikace: "nová AI feature"
  ├─ CEO: business case (stojí to za to? kdo to použije?)
  ├─ CTO: architektura (kam OCR výstup teče, jaké API)
  ├─ AI Engineer: pipeline (input/processing/confidence/fallback/eval)
  ├─ Backend: endpoint + DB migrace pro výsledky OCR
  ├─ Frontend: UI pro review/korekci OCR výstupu
  ├─ QA: test plán (špatně načtené faktury, edge cases)
  ├─ DevOps: deploy checklist
  ├─ Marketing: (jen pokud je to user-facing novinka)
  └─ Docs: changelog + ADR + update knowledge base
```
Tohle accept-criteria mapování je přesně to, co jsi chtěl — a je to teď mechanický proces, ne věc, kterou musíš pokaždé vymýšlet manuálně.

---

## 5. Knowledge System — firemní paměť

Bez tohoto je každá konverzace amnézie. Řešení: složka (ideálně Git repo nebo sdílená Drive/Cowork složka), kterou orchestrátor čte na začátku a zapisuje na konci každého úkolu.

```
/knowledge-base
  ORCHESTRATOR.md          ← routing tabulka, čte se první
  /decisions/               ← ADR-0001-...md, append-only, nikdy se nemaže
  /sop/                     ← 10 SOP definic (feature, bug, release, ...)
  /standards/               ← API konvence, DB konvence, naming, coding style
  /lessons-learned/         ← postmortemy, co se nepovedlo a proč
  changelog.md              ← nejnovější nahoře
  glossary.md               ← trust score, DVP, VIN, STK... domain pojmy
  roadmap.md                ← Now / Next / Later
```

Princip je stejný, jaký už používáš v `digital-vehicle-passport`: **nikdy nepřepisovat, vždy verzovat**. Aplikuj na vlastní firmu to, co navrhuješ pro vozidla — je to konzistentní a zadarmo to dává auditní stopu.

Tohle musí žít mimo jednu konverzaci — buď v Git repu (doporučeno, máš verzování + diff zdarma), nebo ve sdílené Cowork/Drive složce. Bez toho orchestrátor nemá co číst při dalším spuštění.

---

## 6. Event-driven vrstva — co je reálné dnes vs. co je projekt

**Funguje dnes (uvnitř jedné konverzace/session):** Jeden vstupní event (tvůj popis úkolu) spustí celou kaskádu kroků automaticky díky routing tabulce — bez toho, abys manuálně volal každý skill. Tohle je "event-driven" v praktickém smyslu pro jednočlenného founder-operátora.

**Vyžaduje reálný engineering projekt (ne prompting):** Skutečný 24/7 event bus — např. "commit s DB migrací → automaticky vygeneruje OpenAPI spec → TS typy → Kotlin modely → testy" bez člověka u klávesnice — to je infrastrukturní projekt: GitHub Actions / webhooky + codegen skripty + queue.

Fakt, který stojí za zmínku: máš připojené **Cloudflare MCP nástroje** (D1, Workers, KV, R2, Hyperdrive). To je přesně ta infrastruktura, na které by reálný event bus fázi 2 mohl stát — Worker jako listener na webhook, D1 jako stavová DB, Queue jako message bus. Nemusíš to řešit dnes, ale je dobré vědět, že infra už je po ruce a nemusíš platit za nic nového.

---

## 7. Automation roadmap (MVP první)

**Fáze 0 — tento týden, na dílně/u stolu:**
- Připoj/založ knowledge-base složku (Cowork připojená složka nebo Git repo).
- Nahraj šablony (dodáno níže).
- Otestuj orchestrátor na 1 reálném úkolu (např. OCR faktur) a uprav routing tabulku podle toho, co reálně sedí.

**Fáze 1 — 2–4 týdny:**
- Orchestrátor skill se stává výchozím vstupním bodem pro každý nový task v Cowork session.
- Každé rozhodnutí se loguje jako ADR automaticky, ne na vyžádání.
- `TaskCreate` dependency chains se používají reálně pro fan-out na subagenty.

**Fáze 2 — měsíce, reálný engineering projekt:**
- Cloudflare Workers + Queues jako skutečný event bus.
- GitHub Actions pro codegen (schema → typy) při změně DB.
- Worker na Claude Agent SDK, který poslouchá webhooky a sám spouští SOP chain — tady se "AI firma" stává literálně pravdou, s tebou jako schvalovacím gatem pro release/peníze/právo/security.

---

## 8. Rizika — napřímo

- **Plná autonomie bez schvalovací brány = riziko špatného obchodního/bezpečnostního rozhodnutí bez dozoru.** Release, cena, právo, security incident → vždy David, žádná výjimka.
- **Routing table je jen tak dobrá, jak dobré jsou popisy skillů.** Pokud popisy (`description` v SKILL.md) nejsou přesné, orchestrátor routuje špatně. Stojí za to jednou za čas projet audit triggerů (`skill-creator` na to má eval loop).
- **Knowledge base bez disciplíny zapisování = zase amnézie.** Exit criteria v sekci 4 (žádná fáze bez artefaktu) je to, co tomu zabraňuje — ale jen pokud se reálně dodržuje.
