# Standardy

## Databáze
- UUID primární klíče (ne auto-increment int)
- `created_at`, `updated_at` povinně
- soft delete (`deleted_at`), nikdy hard delete u produkčních dat
- audit trail pro citlivé tabulky (kdo/kdy/co změnil)
- migrace musí mít up + down

## API
- REST-first, verzované (`/v1/...`)
- chybové stavy explicitně definované, ne jen "500"
- kontrakt zdokumentovaný (Swagger/OpenAPI) před implementací klienta

## AI
- žádný hardcoded prompt bez verze
- každý AI výstup má confidence + fallback na manuální/starší proces
- AI nikdy nepřepisuje historii vozidla — jen navrhuje (DVP princip)

## Kód
- loose coupling, high cohesion
- tech dluh se zapisuje, ne skrývá (`engineering:tech-debt`)
- refactoring se nemíchá s novou feature ve stejném PR/diffu

## Dokumentace
- ADR nikdy se nepřepisuje — nové rozhodnutí = nové ADR s referencí na staré
- changelog nejnovější nahoře
