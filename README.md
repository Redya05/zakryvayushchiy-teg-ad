# Проект «Закрывающий тег» (заготовка Яндекс Практикума)

Проект выполнен на основе стартового репозитория
[`yandex-praktikum/zakrivayuschiy-teg-ad`](https://github.com/yandex-praktikum/zakrivayuschiy-teg-ad).

## Что внутри

- `index.html` — шапка, лента из шести карточек с лейблами, подвал с кнопкой
  «Сохранить на память».
- `fonts/fonts.css` — подключение шрифтов Inter (вариативный, 400–785) и
  PressStart2P.
- `styles/variables.css` — CSS-переменные: шрифты, цвета, веса, ширина блоков,
  множественный градиентный фон.
- `styles/style.css` — резиновая вёрстка, карточки, лейблы с
  `mix-blend-mode: hard-light`, состояния кнопок и сердца.
- `styles/animations.css` — `@keyframes` для масштабирования сердца и вспышки
  искр; подключение через анимации при `:hover`, `:active`, `.is-liked`.
- `scripts/like.js` — переключение состояния лайка у каждой карточки.

## Открыть

Откройте `index.html` в браузере или поднимите локальный сервер:

```bash
python -m http.server 8000
```
