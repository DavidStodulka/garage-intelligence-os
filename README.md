# Garage Intelligence OS

Operační systém pro DS Auto + Garage Intelligence. Ne sbírka skillů — orchestrátor + knowledge base + SOP, který rozhoduje, kdo na čem dělá a co se kam zapisuje.

## Struktura

```
Garage_Intelligence_OS_Architecture.md   ← hlavní architektura (čti první)
garage-intelligence-os/
  SKILL.md                               ← orchestrátor (instalovatelný Claude skill)
  knowledge-base-starter/
    ORCHESTRATOR.md                      ← vstupní bod KB, čti druhý
    decisions/ADR-template.md            ← šablona pro architektonická rozhodnutí
    sop/01-10                            ← standardizované postupy (feature/bug/release/...)
    changelog.md
    glossary.md
    roadmap.md
    standards.md
```

## Jak to použít

1. Tuhle složku naklonuj/pushni do svého reálného repa (kódová báze DS Auto / Garage Intelligence).
2. Nainstaluj `garage-intelligence-os/` jako Claude skill.
3. `knowledge-base-starter/` přejmenuj/přesuň na trvalé místo (Git nebo sdílená složka) — je to firemní paměť, ne jednorázový export.
4. Otestuj orchestrátor na 1 reálném úkolu (Fáze 0 z roadmap.md).

## Princip

Append-only. ADR, changelog, SOP rozhodnutí se nikdy nepřepisují — jen přibývají. Stejný princip jako Digital Vehicle Passport: nic nezmizí, všechno je verzované.

## Hard stop — eskalace na Davida

Release beyond patch, cokoliv s dopadem na peníze, právní záležitosti nad standardní NDA, security incident — vždy, okamžitě, bez výjimky. Viz `SKILL.md`.
