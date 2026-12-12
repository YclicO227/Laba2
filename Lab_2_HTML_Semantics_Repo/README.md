# DevHire — Lab 2: HTML Markup & Semantics (Variant 09)

Лабораторна робота № 2 з дисципліни «Веб-технології та веб-дизайн» (КПІ, ННІПСА).
Каркас чотирьох сторінок без стилів із семантичною розміткою, EJS-шаблонами, адаптивними зображеннями (`WebP` + `JPG` у `<picture>` / `srcset`), мікророзміткою `Schema.org JobPosting` та `data-i18n` атрибутами.

## Сторінки
- `index.html` — Головна сторінка (`Hero`, метрики платформи, вибрані вакансії)
- `list.html` — Каталог вакансій із формою фільтрації (`aside` + `section` + `article`)
- `details.html` — Деталі вакансії (`JobPosting` JSON-LD, `<dl>`, `<table class="spec-table">` із `<caption>` та `scope`)
- `form.html` — Форма відгуку кандидата (`<fieldset>`, `<legend>`, `<label for>`, валідаційні атрибути)

## Команди
```bash
npm install
npm run dev
npm run lint
npm run build
```
