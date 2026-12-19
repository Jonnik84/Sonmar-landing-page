# SONMAR — лендинг

Односторінковий сайт ТОВ «СОНМАР» (насосні станції та автоматика) українською мовою.

Статичний сайт без збирання: `index.html`, `styles.css`, `script.js`, фото в `images/`.

## Перегляд локально

Відкрийте `index.html` у браузері або запустіть простий сервер:

```bash
python3 -m http.server 8000
```

## Публікація

Підходить будь-який статичний хостинг: GitHub Pages, Netlify, Cloudflare Pages, Vercel — достатньо завантажити вміст репозиторію.

## Мови

Основна мова — українська (`index.html`, відкривається за замовчуванням на `sonmar.com.ua`).
Інші версії генеруються автоматично:

| Мова | Адреса |
|---|---|
| Польська | `sonmar.com.ua/pl/` |
| Румунська | `sonmar.com.ua/ro/` |
| Російська | `sonmar.com.ua/ru/` |

Після будь-якої зміни тексту в `index.html`:

1. Додайте/оновіть переклад у `i18n/translations.py` (ключ — точний український рядок).
2. Запустіть `python3 i18n/build.py` (потрібен `beautifulsoup4`).
3. Закомітьте `index.html`, `i18n/` та папки `pl/`, `ro/`, `ru/`.

Скрипт зупиниться й покаже рядки без перекладу. Файли в `pl/`, `ro/`, `ru/` вручну не редагуйте.

## Каталог з Directus

Блок «Власна торгова марка» бере дані з `data/catalog.json`.
Його створює `catalog/sync.py` з Directus (`directus.sonmar.com.ua`):

- серії й моделі — з `product_family` / `product_groups` / `products` (заводські моделі на сайт не потрапляють);
- прайс-каталог — з `resources` + `resource_variants` (тип «Каталог»), найновіша версія,
  лише якщо файл відкритий у Directus для всіх;
- обкладинка каталогу генерується автоматично з першої сторінки PDF.

Інструкції та інша документація на головній не публікуються: вони на окремому сайті
документації `sonmar.com.ua/docs/` (Cloudflare Worker, не цей репозиторій).

Картинки серій — з Directus: `product_family.image`, якщо порожньо — `brands.logo`. Під час синхронізації
вони копіюються в `images/products/<code>.webp` (560 px, WebP); на сайт Directus напряму не посилається.
Якщо в Directus картинки немає або в токена немає прав на ці поля — береться локальна з `catalog/families.py`.
Шляхи `images/products/<code>.webp` стабільні: на них посилається й сайт документації.

Опис і характеристики серій — поки у `catalog/families.py` (джерело — прайс-каталог 2026.1).
Нова серія з'явиться на сайті після того, як для неї додати запис у цей файл.

Оновлення: GitHub Action `Sync catalog` кожні 6 годин (або вручну: Actions → Sync catalog → Run workflow).
Токен Directus (статичний токен користувача з правом лише на читання колекцій `product_family`, `product_groups`,
`products`, `brands`, `resources`, `resource_variants`, `entity_resources`, `directus_files`) зберігається
в Bitwarden Secrets Manager (EU) під назвою `DIRECTUS_READ_TOKEN`.
У GitHub — лише секрет `BW_ACCESS_TOKEN` (токен machine account Bitwarden з доступом до цього секрету).

## Сторінка 404

`404.html` у корені — GitHub Pages віддає її для будь-якої неіснуючої адреси (крім `/docs/*`,
там своя 404 від Cloudflare Worker). Усі шляхи в ній абсолютні; мова визначається за початком
шляху (`/pl/`, `/ro/`, `/ru/`, інакше українська). При зміні `styles.css` оновлюйте `?v=` і в `404.html`.
Файл `images/sonmar-iq-mark.png` не перейменовувати: на нього посилаються сторінки документації.
