# SOP — Nová DB tabulka

**Trigger:** "potřebuju uložit/nová entita/schema"

**Pořadí:**
1. CTO (`garage-intelligence-architect`) — schema design: UUID, timestamps, audit trail, versioning, soft delete — povinně u všech tabulek
2. Backend — migrace + API endpoint
3. Frontend/Android — typy/modely odvozené ze schema (codegen, pokud existuje; jinak manuálně)
4. QA — test migrace (up/down)
5. Docs — ADR (schema rozhodnutí) + changelog

**Exit artefakty:** schema diff, migrace (up+down), ADR, API kontrakt update.

**Event-driven poznámka:** v ideálním stavu (Fáze 2 roadmapy) tohle triggeruje automaticky codegen pro API/typy/modely. Dnes je to manuální krok v rámci jedné session — funguje, ale není to "real" event bus.
