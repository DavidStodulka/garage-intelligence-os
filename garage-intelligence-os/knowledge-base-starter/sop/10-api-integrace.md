# SOP — API integrace (interní, modul-modul)

**Trigger:** "propojit modul s modulem/sdílet data mezi"

**Pořadí:**
1. CTO — kontrakt rozhraní (verzovaný, REST-first dle standardů)
2. Backend — implementace endpointu/klienta na obou stranách
3. QA — test kontraktu (vč. chybových stavů, ne jen happy path)
4. Docs — Swagger/API doc update + changelog

**Exit artefakty:** API kontrakt (verze), kód obou stran, test report, aktualizovaná API dokumentace.

**Event-driven poznámka:** tohle je přesně ten typ úkolu, který v Fázi 2 (Cloudflare Workers/Queues) půjde automatizovat jako reálný event — dnes řešeno v rámci jedné orchestrované session.
