# Иконки R&W Prep

Два набора, не смешивать в одной роли:

- **Lucide** (как в коде, `lucide-react`): контур, stroke 2, кадр 24 × 24. Для кнопок, полей, алертов,
  карточек. Цвет — перекрасить штрихи переменной (`color/text`, `color/on-primary`, `color/link`…).
- **Pixel** (`public/retro/*.svg`): пиксельные цветные иконки 20–24 px. Только для пунктов SideMenu,
  SectionTitle (звезда) и колонки новостей. Не перекрашивать.

Имя компонента = `icon/<имя lucide>` или `Pixel/<имя>`. Вставка: `(await figma.getNodeByIdAsync(id)).createInstance()`,
для свойства-swap (`Icon#5:18` у Button, `Icon#7:18` у CardLink) передать id компонента.

## Lucide (фрейм Icons `4:2`)

| Иконка | Node id | Где в продукте |
|---|---|---|
| icon/house | `4:8` | главная |
| icon/book-open-text | `4:18` | Reading |
| icon/pen-line | `4:24` | Writing |
| icon/spell-check | `4:31` | Грамматика |
| icon/user-round | `4:37` | Профиль |
| icon/search | `4:43` | поиск |
| icon/arrow-left | `4:49` | «назад» в PageHeader |
| icon/arrow-right | `4:55` | «далее» |
| icon/chevron-right | `4:60` | ListItem, CardLink |
| icon/heart | `4:65` | избранное, EmptyState избранного |
| icon/check | `4:70` | Checkbox, Segmented, Chip |
| icon/x | `4:76` | закрыть Dialog |
| icon/circle | `4:81` | вариант ответа, пусто |
| icon/circle-dot | `4:87` | вариант ответа, выбран |
| icon/circle-check | `4:93` | верно |
| icon/circle-x | `4:100` | неверно, ошибка поля |
| icon/clock | `4:106` | таймер |
| icon/list-checks | `4:115` | тест урока |
| icon/volume-2 | `4:122` | «Тыңдау» (озвучка) |
| icon/book-open | `4:128` | мәтін Reading |
| icon/lightbulb | `4:135` | совет |
| icon/quote | `4:141` | цитата-дәлел в тексте |
| icon/file-text | `4:150` | эссе |
| icon/play | `4:155` | начать |
| icon/flag | `4:160` | завершить тест |
| icon/map-pin | `4:166` | «показать в тексте» |
| icon/rotate-ccw | `4:172` | пройти снова, повторить |
| icon/shuffle | `4:181` | случайные вопросы |
| icon/clipboard-list | `4:191` | пробный тест |
| icon/info | `4:198` | Alert Info |
| icon/triangle-alert | `4:205` | Alert Warning |
| icon/chart-line | `4:211` | Task 1, линейный график |
| icon/chart-column | `4:219` | Task 1, столбцы |
| icon/chart-pie | `4:225` | Task 1, круговая |
| icon/scan-search | `4:235` | 404, поиск по тексту |
| icon/history | `4:242` | история результатов |
| icon/log-in | `4:249` | вход |
| icon/user-plus | `4:257` | регистрация |
| icon/eye | `4:263` | показать пароль |
| icon/palette | `4:272` | оформление |
| icon/mail | `4:278` | сброс пароля |
| icon/list-ordered | `4:288` | порядок вопросов |
| icon/clock-3 | `4:294` | время урока |
| icon/layers | `4:301` | тақырыптар |
| icon/square | `4:306` | чекбокс пустой |

Нужной иконки нет — импортировать SVG lucide через `figma.createNodeFromSvg` (с `width`, `height`,
`viewBox`), перекрасить переменной и сообщить, что её стоит добавить в фрейм Icons.

## Pixel (фрейм «Pixel icons» `23:276`)

| Иконка | Node id | Где |
|---|---|---|
| Pixel/house | `23:277` | меню: Басты |
| Pixel/book | `23:346` | меню: Reading |
| Pixel/pen | `23:458` | меню: Writing |
| Pixel/abc | `23:500` | меню: Грамматика |
| Pixel/user | `23:592` | меню: Профиль |
| Pixel/star | `23:635` | SectionTitle, звёзды у логотипа |
| Pixel/bulb | `23:684` | Күн кеңесі |
| Pixel/news | `23:732` | Жаңалықтар |
| Pixel/poll | `23:797` | Сауалнама |
| Pixel/smile | `23:846` | мем дня |
| Pixel/heart | `23:896` | Таңдаулылар в меню |
| Pixel/clock | `23:942` | Нәтижелер тарихы в меню |
