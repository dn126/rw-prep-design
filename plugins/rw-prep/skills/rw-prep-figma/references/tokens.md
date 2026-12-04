# Токены R&W Prep

Источник правды — `src/styles/tokens.css` в проекте rw-prep. Тест `tokens.test.ts` проверяет пары:
текст ≥ 4.5:1, UI ≥ 3:1. Новых цветов не вводить: нужен цвет — выбери роль из таблицы.

Привязка в Figma:

```js
const v = await figma.variables.getVariableByIdAsync('VariableID:3:10');
node.fills = [figma.variables.setBoundVariableForPaint({ type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', v)];
```

## Коллекция «Color» (`VariableCollectionId:3:4`, одна мода Light)

| Переменная | Variable id | HEX | CSS | Роль |
|---|---|---|---|---|
| color/bg | `VariableID:3:5` | #FFFFFF | `--bg` | фон страницы |
| color/surface | `VariableID:3:6` | #FFFFFF | `--surface` | карточки, поля, диалоги |
| color/surface-2 | `VariableID:3:7` | #FFFFE5 | `--surface-2` | подсветка строки, hero, skeleton |
| color/border | `VariableID:3:8` | #000000 | `--border` | тонкие разделители |
| color/border-strong | `VariableID:3:9` | #000000 | `--border-strong` | рамки контролов |
| color/text | `VariableID:3:10` | #000000 | `--text` | основной текст |
| color/text-2 | `VariableID:3:11` | #333333 | `--text-2` | подписи, мета |
| color/primary | `VariableID:3:12` | #000099 | `--primary` | Primary-кнопка, заполненный прогресс |
| color/primary-hover | `VariableID:3:13` | #000066 | `--primary-hover` | hover Primary |
| color/on-primary | `VariableID:3:14` | #FFFFFF | `--on-primary` | текст на primary |
| color/link | `VariableID:3:15` | #0000CC | `--link` | ссылки, заголовки карточек |
| color/primary-soft | `VariableID:3:16` | #FFFFCC | `--primary-soft` | Info-алерт, значение слайдера |
| color/accent | `VariableID:3:17` | #FFCC00 | `--accent` | жёлтые акценты |
| color/accent-text | `VariableID:3:18` | #805300 | `--accent-text` | текст на светлом жёлтом |
| color/success | `VariableID:3:19` | #006600 | `--success` | верно, рамка Success |
| color/success-soft | `VariableID:3:20` | #E5FFE5 | `--success-soft` | фон Success |
| color/error | `VariableID:3:21` | #CC0000 | `--error` | ошибка, неверно |
| color/error-soft | `VariableID:3:22` | #FFE5E5 | `--error-soft` | фон Error |
| color/error-strong | `VariableID:21:283` | #990000 | `--error-strong` | текст ошибки на светлом красном |
| color/warning | `VariableID:3:23` | #805300 | `--warning` | Warning-рамка и иконка |
| color/warning-soft | `VariableID:3:24` | #FFFFCC | `--warning-soft` | фон Warning |
| color/focus | `VariableID:3:25` | #0000CC | `--focus` | рамка фокуса 3 px |
| color/menu | `VariableID:21:274` | #FFCC00 | `--menu` | левая колонка SideMenu, квадраты иконок |
| color/news | `VariableID:21:275` | #E0E080 | `--news` | правая колонка NewsColumn |
| color/frame | `VariableID:21:276` | #000000 | `--frame` | толстые рамки 2–3 px |
| color/badge | `VariableID:21:277` | #CC0000 | `--badge` | RetroBadge |
| color/on-badge | `VariableID:21:278` | #FFFFFF | `--on-badge` | текст RetroBadge |
| color/btn-face | `VariableID:21:279` | #D4D0C8 | `--btn-face` | серая кнопка Win98 |
| color/btn-light | `VariableID:21:280` | #FFFFFF | `--btn-light` | светлая грань кнопки |
| color/btn-shade | `VariableID:21:281` | #808080 | `--btn-shade` | тень поля ввода |
| color/btn-dark | `VariableID:21:282` | #404040 | `--btn-dark` | тёмная грань кнопки |
| color/hr | `VariableID:21:284` | #999999 | `--hr` | пунктир между строками списка |
| color/chart-1 … chart-6 | `VariableID:3:26` … `3:31` | #0000CC, #B35900, #007A00, #990099, #CC0000, #006666 | `--chart-1…6` | серии графиков Task 1 |

## Коллекция «Spacing & Radius» (`VariableCollectionId:3:32`)

| Переменная | Variable id | Значение |
|---|---|---|
| space/1, 2, 3, 4, 5, 6, 8 | `VariableID:3:33` … `3:39` | 4, 8, 12, 16, 20, 24, 32 (N × 4 px, как в Tailwind) |
| radius/sm, md, lg | `VariableID:3:40` … `3:42` | 0 — в ретро-стиле контролы и карточки прямоугольные |
| radius/full | `VariableID:3:43` | 999 — только для круглых элементов (ручка Switch) |
| size/target | `VariableID:3:44` | минимальная цель нажатия, 48 |

Частые значения на экранах: padding контента 20/16, gap секций 20, padding карточки 16, высота
поля и кнопки 48, рамки 2 px (контролы, карточки), 3 px (меню, новости, диалог, линия под шапкой).

## Текстовые стили

В Figma нет шрифтов из кода, поэтому стоят замены. Шрифт руками не задавать — только стиль.

| Стиль | Figma | Размер | В коде |
|---|---|---|---|
| Heading/H1 | Pangolin Regular | 26 | Comic Sans MS (`--app-font-display`) |
| Heading/H2 | Pangolin Regular | 20 | Comic Sans MS |
| Heading/H3 | Pangolin Regular | 16 | Comic Sans MS |
| Body/Regular | Noto Sans Regular | 13 | Verdana / Tahoma, корень 13 px |
| Body/Semibold | Noto Sans Bold | 13 | Verdana bold |
| Body/Small | Noto Sans Regular | 11 | Verdana |
| Label/Button | Noto Sans Bold | 13 | Verdana bold |
| Label/Caption | Noto Sans Bold | 11 | Verdana bold |
| Label/Badge | Noto Sans Bold | 10 | Verdana bold |
| Reading/Body | PT Serif Regular | 15 | Georgia (тексты Reading) |
| Reading/Accessible | Atkinson Hyperlegible | 15 | настройка «удобочитаемый шрифт» |
| Display/Logo | Chewy Regular | 36 | Chewy (логотип) |
| Display/News | Pangolin Regular | 24 | заголовок «Жаңалықтар!» |
