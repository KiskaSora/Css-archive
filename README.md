# CSS Archive

Авторский каталог CSS для SillyTavern · KiskaSora.

Статический сайт без сборки. Для GitHub Pages: Settings → Pages → Deploy from a branch → main / (root).

Публичные модификации находятся в `catalog/index.json`. Студия сохраняет черновики локально и экспортирует JSON для ручной публикации. Не размещайте токены в репозитории. Избранное и подборки хранятся в браузере.

Иллюстрации и реальные скриншоты будут добавлены автором. Тестовые правила помечены как непроверенные. Kitsune Temple и Floating CSS Editor не изменяются.

## Структура

- `catalog/index.json`: schemaVersion 1, массив `items` с id, двуязычными name/description, category, devices, version, status, updated, tags, css, previews, requires, conflicts.
- `catalog/site.json`: пути `heroImage`, `mascotImage`, настройки автора.
- `assets/`: CSS, JS, логотип и будущие иллюстрации. Для картинок используйте относительные пути assets/… или catalog/… .
- `#/studio`: локальный авторский редактор; экспортированный объект добавляется в `items` вручную. Публикуйте только проверенный CSS; статус draft виден в каталоге.

Для разработки: `python -m http.server 8000` из корня. Откройте http://localhost:8000/. После изменения ресурсов обновите параметр версии в index.html и app.js при необходимости.
