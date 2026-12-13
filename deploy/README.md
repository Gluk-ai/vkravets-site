# Деплой: vkravets.com на дроплете CorePulse

Сайт статичный, собирать нечего: сервер держит клон ветки `main` и раз в 5 минут подтягивает её.
GitHub Pages остаётся включённым как запасной вариант (файл `CNAME` не удалять).

## Первый раз
Команды — в Brain: Projects/vkravets-site.md («Перенос на дроплет»). Кратко: клон в `/opt/vkravets`,
том в Caddy, блок `deploy/Caddyfile.vkravets` в `/opt/n8n/Caddyfile`, cron на `git pull`, DNS в Porkbun.

## Обновление
Само: пуш в `main` → через ≤5 мин на сайте. Вручную сразу: `git -C /opt/vkravets pull -q --ff-only`.

## Откат на GitHub Pages
Porkbun → DNS vkravets.com: A-записи на 185.199.108.153, 185.199.109.153, 185.199.110.153,
185.199.111.153; `www` — CNAME `gluk-ai.github.io`. Сертификат GitHub выпустит сам (до часа).
