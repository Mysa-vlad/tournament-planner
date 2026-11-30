# Навантаження: ai-check @ `a40648b`

Ціль: https://tournament-planner-staging.onrender.com · версія 0.1.0 · SHA `a40648b6d2b70cbf8d39a992937607abc0ba07d8`
autocannon: 10 з'єднань × 20 с × 1 повтори · дані: 20 турнірів × 16 команд
Відтворення: `npm run load -- https://tournament-planner-staging.onrender.com --label=ai-check`

Медіана за повторами; латентність у мс (з часу кожного запиту); розкид — min–max p99 між повторами.

| Сценарій | p50 | p95 | p99 | розкид p99 | RPS | помилки | event loop p99 | RSS, МБ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L1 | 63.1 | 137.2 | 233.9 | 233.9–233.9 | 131 | 0 | 99.8 | 84.4 |
