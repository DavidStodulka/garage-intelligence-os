# SOP — Release

**Trigger:** "vydat/nasadit/ship it"

**Pořadí:**
1. QA — go/no-go na základě test reportu
2. DevOps (`engineering:deploy-checklist`, `devops-cloud-architect`) — checklist, rollback plán
3. **David — schválení** (vždy, bez výjimky, nad rámec patche)
4. DevOps — nasazení + monitoring
5. Docs — changelog entry

**Exit artefakty:** vyplněný deploy checklist, rollback plán, changelog entry.

**Eskalace na Davida:** vždy před release nad rámec drobného patche. Rollback rozhodnutí při výpadku > 1h → David okamžitě.
