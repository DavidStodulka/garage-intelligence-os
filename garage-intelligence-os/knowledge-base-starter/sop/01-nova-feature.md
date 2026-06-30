# SOP — Nová feature

**Trigger:** požadavek typu "add/build/vytvoř/chci aby šlo"

**Pořadí:**
1. CEO (`ceo-product-strategist`) — business case, go/no-go, priorita
2. CTO (`garage-intelligence-architect`, `engineering:architecture`) — ADR, API kontrakt
3. DB (pokud nutné) — schema diff
4. Backend ‖ Frontend ‖ Android (paralelně, po zamčení API kontraktu)
5. QA (`quality-assurance-lead`, `engineering:testing-strategy`) — test plán + report
6. DevOps (`engineering:deploy-checklist`) — release
7. Marketing (jen pokud user-facing) — draft komunikace
8. Docs — changelog + ADR archivace

**Exit artefakty:** ADR, schema diff (pokud), kód diff, test report, changelog entry.

**Eskalace na Davida:** scope nad rámec MVP, cena/monetizace dotčena.
