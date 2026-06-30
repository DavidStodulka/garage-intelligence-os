# SOP — Nový AI model / scoring

**Trigger:** "vyzkoušet model/scoring/predikce"

**Pořadí:**
1. AI Engineer (`ai-systems-engineer`) — Problem → Data → Pipeline → Evaluation → Model → Prompt → Deployment
2. Data (`automotive-data-scientist`) — data dostupnost, kvalita, scoring metodika
3. CTO — observabilita, verzování promptu/modelu (nikdy hardcoded)
4. QA — eval na testovací sadě, edge cases
5. DevOps — nasazení s fallbackem na starý model/manuální proces
6. Docs — ADR (proč tento model/metodika) + changelog

**Exit artefakty:** eval report (accuracy/confidence/edge cases), ADR, fallback plán, verzovaný prompt/model config.

**Pravidlo (vždy dodržet u automotive AI):** AI nikdy nepřepisuje historii vozidla — pouze navrhuje, vše musí být sledovatelné (Digital Vehicle Passport princip).
