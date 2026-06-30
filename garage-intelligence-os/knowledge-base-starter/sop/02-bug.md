# SOP — Bug

**Trigger:** "nefunguje/padá to/špatně počítá"

**Pořadí:**
1. QA / Backend (`engineering:debug`) — reprodukce, izolace, diagnóza
2. Backend/Frontend/Android (podle kde je bug) — fix
3. QA — regresní test
4. DevOps — hotfix release (`engineering:deploy-checklist`)
5. Docs — changelog entry + pokud systémová příčina, ADR/lessons-learned

**Exit artefakty:** root cause (1 věta), fix diff, regresní test, changelog entry.

**Eskalace na Davida:** pokud bug způsobil ztrátu dat nebo má bezpečnostní dopad → traktuj jako security incident (SOP 08).

**Levnější hack:** u jednorázového drobného UI bugu lze přeskočit CEO/CTO krok úplně — rovnou debug → fix → test → release.
