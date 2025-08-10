# PPTX → RU Translator (Netlify, free Google Translate)

Готовый проект к деплою. Бесплатный перевод через неофициальный Google Translate, без ключей.

## Deploy (Git → Netlify)

1) Залейте содержимое в **публичный GitHub**‑репозиторий.
2) В Netlify → Add new site → Import from Git → выберите репо.
3) Settings:
   - Publish directory: `public`
   - Functions directory: `netlify/functions`
   - Build command: пусто
4) Deploy. Откройте `/.netlify/functions/translate` — должен быть ответ `405`.
5) Откройте сайт и протестируйте загрузку `.pptx`.

## Локально
```
npm i -g netlify-cli
npm i
netlify dev
```

## Примечания
- Функция — CommonJS, экспорт `exports.handler`.
- `fetch`: используем нативный, а если его нет — динамический импорт `node-fetch` (добавлен в deps и external_node_modules).
- Перевод идет батчами, чтобы не упираться в лимит URL.
