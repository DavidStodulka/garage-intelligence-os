# SOP — Refactoring / tech dluh

**Trigger:** "uklidit kód/tech dluh/zpomaluje se"

**Pořadí:**
1. CTO (`engineering:tech-debt`, `garage-intelligence-architect`) — identifikace, kategorizace, priorita (dopad × cena)
2. Backend/Frontend/Android (podle oblasti) — refactor
3. QA — regresní testy (refactoring nesmí změnit chování, jen strukturu)
4. Docs — lessons-learned/ADR, pokud refactor odhalil systémový problém

**Exit artefakty:** tech debt item (popis + dopad + cena), diff, regresní test report.

**Pravidlo:** refactoring nikdy nejede souběžně s novou feature na stejném modulu — buď/nebo, jinak se nedá review.

**Levnější hack:** pokud dluh nikoho nebrzdí (jen "není to krásné"), nedělej ho. Priorita = dopad na rychlost vývoje nebo riziko, ne estetika.
