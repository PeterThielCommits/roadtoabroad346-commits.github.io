# Қолдау.Жол — live MVP

**Постоянный адрес приложения:** https://roadtoabroad346-commits.github.io/

Этот репозиторий — источник продакшн-сборки (`dist`) MVP хакатона MAMA-PRO.
Каждый push в `main` автоматически публикует новую версию через GitHub Actions:
один и тот же QR-код / URL всегда открывает актуальную сборку, независимо от
pull request'ов и номеров версий основного репозитория.

## Как обновить

```bash
npm run build          # в основном репозитории MAMA-PRO-Hackathon
# скопировать содержимое dist/ в этот репозиторий (404.html = копия index.html)
git add -A && git commit -m "deploy: <version>" && git push origin main
```

GitHub Actions (`.github/workflows/deploy.yml`) сам включает Pages и публикует сайт.

## Структура

- `index.html` + `assets/` — сборка Vite (production CORE)
- `404.html` — SPA-fallback для прямых маршрутов (`/specialists`, `/compare`, …)
- `sw.js` + `app-shell.json` + `offline.html` — PWA service worker (оффлайн-режим)
- `.nojekyll` — отключает Jekyll-обработку
