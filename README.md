# BLACKTHORN // Рассекреченный полевой архив

Статический интерактивный сайт в эстетике рассекреченной полевой монографии (A24 / Archival Charcoal & Bone Paper) для военного био-триллера **«Blackthorn»**.

## Структура файлов
- `index.html` — основная страница архива (со встроенной SVG-иконкой `favicon`)
- `styles.css` — стили, типографика и режимы оформления
- `script.js` — полные 4 главы, 15 досье, 2D SVG-граф связей, схемы и аудиодвижок
- `assets/operative.jpg` — схема экипировки оперативника
- `assets/hk416d.jpg` — схема карабина HK416D
- `assets/act1-fluorescent.mp3` — фоновый звук люминесцентной лампы (Акт I)
- `assets/act2-rain.mp3` — дождь по стеклу и крыше автомобиля (Акт II)

> **Важно:** при загрузке на GitHub Pages загружайте папку `assets/` целиком вместе с файлами — не извлекайте JPG/MP3 в корень, иначе пути `assets/...` вернут 404.

## Публикация на GitHub Pages
1. Загрузите `index.html`, `styles.css`, `script.js`, `README.md` и папку `assets/` в корень репозитория GitHub.
2. Перейдите в **Settings → Pages**.
3. В разделе **Build and deployment** выберите `Deploy from a branch`, ветку `main` и папку `/ (root)`.
4. Сохраните — сайт станет доступен по адресу `https://<username>.github.io/<repo>/`.
