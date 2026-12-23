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

## Админка автора

`admin.html` — отдельная панель публикации. Вход через fine-grained PAT аккаунта KiskaSora, ограниченный репозиторием Css-archive: Contents Read and write, Metadata Read (автоматически). Токен только в памяти страницы; не сохраняется и не публикуется. Создание, обновление и удаление записей, загрузка PNG/JPEG/WebP с преобразованием в WebP, локальные текстовые черновики. Публикация JSON и изображений — единый git-коммит без force push. Если main изменился с момента входа, обновите каталог перед повтором. Старые изображения при удалении записи остаются в истории/репозитории. Новые выбранные изображения не сохраняются в локальных черновиках. Админка требует современный браузер, HTTPS и доступ к api.github.com.

## Гайды и конструкторы

`kind` (css по умолчанию, guide, builder), `steps` — массив {title, body, code?}, где title/body имеют ru/en. `builder` — {template, controls, preview}. В шаблоне `{{key}}` заменяется типизированным значением. text/url подставляются как CSS-строки в кавычках (url внутри url(...)); number/color/select — без кавычек. Контролы: key, label ru/en, type, default, min/max/step или options [{value,label}]. Превью — условное, не фактический DOM SillyTavern. Не проверенные в Таверне примеры имеют status draft. Готовый CSS и гайды/конструкторы используют один каталог.
