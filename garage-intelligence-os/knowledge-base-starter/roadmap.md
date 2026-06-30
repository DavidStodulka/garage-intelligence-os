# Roadmap

## Fáze 0 — tento týden
- Připojit tuto knowledge-base složku (Git nebo Cowork/Drive)
- Naimportovat šablony (ADR, SOP, changelog, glossary)
- Otestovat orchestrátor na 1 reálném úkolu end-to-end

## Fáze 1 — 2-4 týdny
- Orchestrátor jako výchozí vstupní bod pro netriviální požadavky
- ADR se zapisují automaticky po každém rozhodnutí
- TaskCreate fan-out reálně používaný (ne jen popisovaný)

## Fáze 2 — měsíce, reálný engineering projekt
- Cloudflare Workers + Queues jako skutečný event bus (24/7, mimo session)
- GitHub Actions pro codegen (DB schema → API typy → frontend/Android modely)
- Claude Agent SDK worker reagující na webhooky (ne jen na chat zprávy)

**Poznámka:** Fáze 2 je projekt, ne "nastavení." Nepodceňovat cenu (čas, údržba, monitoring).
