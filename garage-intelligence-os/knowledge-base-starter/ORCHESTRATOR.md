# ORCHESTRATOR.md — čte se první, v každé nové session

Tohle je vstupní bod firemní paměti. Pokud pracuješ na DS Auto / Garage Intelligence úkolu, přečti tento soubor jako první, než začneš cokoliv navrhovat.

## Co je tahle složka

`/knowledge-base` je dlouhodobá paměť firmy. Žije mimo jednu konverzaci — v Git repu nebo sdílené Cowork/Drive složce. Orchestrátor (skill `garage-intelligence-os`) z ní čte na začátku úkolu a zapisuje do ní na konci.

## Struktura

```
/knowledge-base
  ORCHESTRATOR.md          ← tento soubor
  /decisions/               ← ADR-0001-...md, append-only
  /sop/                     ← 10 SOP definic
  /standards/               ← API/DB/naming konvence
  /lessons-learned/         ← postmortemy
  changelog.md
  glossary.md
  roadmap.md
```

## Pravidlo č. 1 — nikdy nepřepisovat

Nic se nemaže ani nepřepisuje. Nový stav = nový záznam s timestampem. Stejný princip jako u Digital Vehicle Passport: historie je posvátná, je to auditní stopa.

## Pravidlo č. 2 — žádná fáze bez artefaktu

Pokud orchestrátor spustí business analýzu / architekturu / backend / QA / atd., každá fáze musí skončit konkrétním zapsaným artefaktem v této složce. Bez zápisu se příští session "neamnezíruje" — ale jen pokud se zapíše.

## Pravidlo č. 3 — eskalace na Davida

Release nad rámec patch, peníze, právo nad rámec standardní NDA, security incident → vždy David, bez výjimky, bez čekání.

## Jak to používat (David, dílna verze)

1. Nová session → nejdřív otevři tuhle složku (připoj ji v Cowork nebo dej Claude přístup k repu).
2. Popiš úkol normálně, jako bys ho dával člověku.
3. Claude (skill `garage-intelligence-os`) klasifikuje, rozjede roli, a na konci ti řekne "co udělat teď."
4. Artefakty kontroluj v `/decisions` a `changelog.md` — tam je vidět, co se reálně stalo.
