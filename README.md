# Fit Tracker AI — Cloudflare Direct Upload

Эта сборка специально для Cloudflare Pages Direct Upload.

Внутри НЕТ:
- wrangler.toml
- functions/

Вместо этого используется:
- _worker.js

Почему:
Cloudflare dashboard drag-and-drop не поддерживает загрузку папки functions/ для Pages Functions. Для Direct Upload используется advanced mode через _worker.js.

Загружай на Cloudflare именно эту папку целиком:
- index.html
- manifest.json
- check.html
- _worker.js
- .nojekyll

После деплоя добавь Environment Variable:
OPENAI_API_KEY

И сделай Redeploy.
