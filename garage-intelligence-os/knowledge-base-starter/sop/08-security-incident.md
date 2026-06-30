# SOP — Security incident

**Trigger:** "únik/hacknuli/podezřelý přístup" — NEJVYŠŠÍ PRIORITA, vždy okamžitě

**Pořadí (paralelně, ne sériově — čas je kritický):**
1. **David — okamžitá notifikace, bez čekání na analýzu** (`engineering:incident-response`)
2. Security (`cybersecurity-engineer`) — rozsah, dopad, zastavit aktivní hrozbu
3. DevOps — izolace/rollback postiženého systému
4. Legal (`legal:*`) — GDPR notifikační povinnost (72h pravidlo, pokud osobní data dotčena)
5. Docs — postmortem do `/lessons-learned/`, ne do běžného changelogu

**Exit artefakty:** timeline incidentu, root cause, postmortem, GDPR assessment (pokud relevantní).

**Eskalace na Davida:** vždy, ihned, žádná výjimka, žádné čekání na "kompletní obrázek."
