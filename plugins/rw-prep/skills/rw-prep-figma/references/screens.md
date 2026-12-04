# Экраны R&W Prep (страница Screens, node `3:2`)

Новый экран собирай по образцу ближайшего: клонируй его (`frame.clone()`) или повтори структуру.

## Структура мобильного экрана (390)

```
FRAME "NN Название"              390 × ≥844, fill color/bg, clip
├── content (VERTICAL, padding 20/16/40/16, gap 20, FILL)
│   ├── SideMenu  Layout=Mobile, Active=<раздел>
│   ├── PageHeader  Title, Subtitle, Show back
│   └── … секции страницы (FILL)
└── AppHeader (в старых экранах лежит поверх content, y = 0)
```

## Структура десктопа (1024)

```
FRAME "Dn Название · desktop 1024"   VERTICAL, padding-top 8, gap 12
├── AppHeader (FILL)
├── columns (HORIZONTAL, gap 12)
│   ├── SideMenu  Layout=Desktop (180)
│   ├── main (VERTICAL, gap 16, FILL)
│   └── NewsColumn (230)
└── SiteFooter
```

## Секции и экраны

| Секция | Экраны (node id) |
|---|---|
| 1 · Learn: Home → Grammar → Lesson → Quiz (`9:274`) | 01 Home `10:274` · 02 Grammar `10:464` · 03 Topic `10:643` · 04 Lesson `11:274` · 05 Quiz question `11:386` · 06 Quiz result `11:488` |
| 2 · Writing (`9:275`) | 07 Writing hub `12:274` · 08 Writing task `12:445` · 09 Essay editor `12:604` · 10 Essay feedback `12:716` |
| 3 · Reading (`9:276`) | 11 Reading hub `14:274` · 12 Passage questions `14:413` · 13 Passage review `14:539` · 14 Mock test rules `14:639` |
| 4 · Account & Search (`9:277`) | 15 Search `16:274` · 16 Profile `16:407` · 17 Sign up error `16:573` |
| 5 · Responsive desktop (`9:278`) | D1 Home `24:16682` · D2 Lesson `24:18141` |
| 6 · Account (плагин) | 18 Sign in · 19 Reset · 20 Reset sent · 21–22 Favourites · 23 History · 24–25 My essays |
| 7 · Mock test & states (плагин) | 26–27 Mock test · 28 404 · 29 Loading · 30 Offline & error · 31 About · 32 Essays empty |
| 8 · Desktop (плагин) | D3 Mock test · D4 History · D5 Sign in |

Секции 6–8 создаёт локальный плагин `tools/figma-finish/` проекта rw-prep; их node id появятся после запуска.

## Проверочные экраны скилла (секция `32:17689`)

Собраны агентом строго по SKILL.md, проверены аудитом и снимком (2026-12-05). Хорошие образцы для копирования.

| Экран | Node id | Что проверяет |
|---|---|---|
| T1 Form · Sign in | `32:17690` | TextField + Message, PasswordField, Primary-кнопка с иконкой, ссылка |
| T2 List · Favourites | `32:18302` | SectionTitle, список ListItem с избранным |
| T3 Modal · Delete essay | `32:18982` | затемнение + Dialog, Secondary / Danger |
| T4 Empty · History | `32:19611` | EmptyState с иконкой и действием |
| T5 Settings · Profile | `32:20214` | Segmented, Switch, Slider, Checkbox, Select |

## Аудит экрана

```js
let raw = 0, noStyle = 0;
for (const n of frame.findAll(() => true)) {
  let inInst = false;
  for (let p = n.parent; p && p !== frame; p = p.parent) if (p.type === 'INSTANCE') { inInst = true; break; }
  if (inInst || n.type === 'INSTANCE') continue;
  for (const key of ['fills', 'strokes']) if (Array.isArray(n[key])) for (const p of n[key])
    if (p.type === 'SOLID' && !(p.boundVariables && p.boundVariables.color) && n.name !== 'backdrop 50%') raw++;
  if (n.type === 'TEXT' && !n.textStyleId) noStyle++;
}
return { raw, noStyle };
```

Норма: `raw = 0`, `noStyle = 0`. Единственное разрешённое исключение — `backdrop 50%` модального окна.

## Маршруты приложения → экраны

| Маршрут | Экран |
|---|---|
| `/` | 01, D1 |
| `/grammar`, `/grammar/:category`, `/grammar/:category/:lesson` | 02, 03, 04, D2 |
| `/quiz/lesson/:id`, `/quiz/category/:id`, `/quiz/random` | 05, 06 |
| `/writing`, `/writing/tasks/:id`, `/writing/tasks/:id/write`, `/writing/essays/:id` | 07, 08, 09, 10 |
| `/writing/essays` | 24, 25, 32 |
| `/reading`, `/reading/passages/:slug`, `/reading/mock` | 11, 12, 13, 14, 26, 27, D3 |
| `/search` | 15 |
| `/profile` | 16 |
| `/favorites`, `/history` | 21, 22, 23, D4 |
| `/auth/sign-in`, `/auth/sign-up`, `/auth/reset` | 18, 17, 19, 20, D5 |
| `/about`, `/privacy`, `/contact` | 31 |
| `*` | 28 |
