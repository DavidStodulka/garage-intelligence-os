# Glosář

- **DVP (Digital Vehicle Passport)** — digitální identita vozidla, append-only historie, trust levels.
- **ADR (Architecture Decision Record)** — zápis rozhodnutí, append-only, nikdy se nepřepisuje.
- **Orchestrátor** — skill `garage-intelligence-os`, vstupní bod pro klasifikaci a routing úkolů.
- **SOP** — standardizovaný postup pro typ úkolu (feature/bug/release/...).
- **Trust score** — skóre důvěryhodnosti vozidla/historie odvozené z dat a inspekcí.
- **Event bus (plánovaný)** — Fáze 2: Cloudflare Workers/Queues, reálné 24/7 automatické triggerování procesů mimo session.
