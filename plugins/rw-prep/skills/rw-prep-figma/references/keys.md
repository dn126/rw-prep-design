# Компоненты R&W Prep

Файл `7TTDvRQxGDcCCQ276lwL1p`, страница **UI Kit** (node `0:1`). Библиотека не опубликована (тариф Starter),
поэтому компоненты берутся по **node id** внутри этого файла:

```js
const set = await figma.getNodeByIdAsync('5:90');
const variant = set.children.find(c => c.name === 'Variant=Primary, State=Default');
const btn = variant.createInstance();
btn.setProperties({ 'Label#5:0': 'Бастау', 'Show icon#5:9': false });
```

Ключи свойств содержат суффикс (`Label#5:0`). Надёжнее искать ключ по префиксу имени:
`Object.keys(inst.componentProperties).find(k => k.split('#')[0] === 'Title')`.
Значения вариантов-булевых — строки: `{ Selected: 'true' }`.

## Фрейм «UI Kit · Core components» (`5:2`)

| Компонент | Тип | Node id | Варианты | Свойства |
|---|---|---|---|---|
| Logo/Mark | component | `5:24` | — | — |
| Logo/Full | component | `5:26` | — | — |
| Button | set (8) | `5:90` | Variant = Primary, Secondary, Ghost, Danger × State = Default, Disabled | `Label#5:0` text, `Show icon#5:9` bool, `Icon#5:18` swap |
| IconButton | component | `5:94` | — | `Icon#5:27` swap (по умолчанию search — всегда задавай свою), 48 × 48 |
| Badge | set (6) | `5:113` | Tone = Neutral, Primary, Success, Error, Warning, Accent | `Label#5:28` text |
| Chip | set (2) | `5:125` | Pressed = false, true | `Label#5:35` |
| Switch | set (2) | `5:137` | On = false, true | `Label#5:38` |
| Segmented option | set (2) | `5:149` | Selected = false, true | `Label#5:41`; ставь 2–4 штуки в рамку `color/btn-face` + 2 px `color/frame`, padding 4, gap 4 |
| TextField | set (3) | `6:63` | State = Default, Focus, Error | `Label#6:0`, `Value#6:4`, `Message#33:0` (подсказка или текст ошибки) |
| AnswerOption | set (5) | `6:110` | State = Idle, Selected, Correct, Incorrect, Missed | `Marker#6:8` (буква), `Text#6:14` |
| QuestionDot | set (6) | `6:126` | State = Empty, Answered, Correct, Incorrect × Current = true, false (Current=true только у Empty и Answered) | `Number#6:20` |
| Timer | set (2) | `6:140` | Warning = false, true (true при ≤ 5 мин) | `Time#6:27` |
| Alert | set (4) | `6:175` | Tone = Info, Success, Warning, Error | `Title#6:30`, `Text#6:35` |
| ProgressBar | component | `6:179` | — | — |
| AppHeader | component | `7:316` | — | логотип + звёзды, линия 3 px снизу |
| PageHeader | component | `7:345` | — | `Title#7:6`, `Subtitle#7:7`, `Show back#7:8` |
| FavoriteToggle | set (2) | `7:364` | Pressed = false, true | — |
| ListItem | component | `7:368` | — | `Title#7:9`, `Subtitle#7:10`, `Number#7:11`, `Show badge#7:12`, `Show favourite#7:13`, `Show chevron#7:14` |
| CardLink | component | `7:384` | — | `Title#7:15`, `Description#7:16`, `Meta#7:17`, `Icon#7:18` swap, `Show meta#7:19` |

## Фрейм «UI Kit · Retro components» (`23:274`)

| Компонент | Тип | Node id | Варианты | Заметки |
|---|---|---|---|---|
| Pixel/house, book, pen, abc, user, star, bulb, news, poll, smile, heart, clock | component | см. icons.md | — | пиксельные иконки меню |
| RetroBadge | set (3) | `23:995` | Kind = NEW, FREE, HOT | красная плашка, белый текст |
| Logo/Retro | component | `23:997` | — | Chewy + звёзды |
| SideMenu | set (10) | `23:5835` | Layout = Desktop, Mobile × Active = Басты, Reading, Writing, Грамматика, Профиль | жёлтая колонка `color/menu`, поиск, доп. ссылки |
| MemeCard | component | `23:5837` | — | English Meme of the Day |
| NewsColumn | component | `23:5910` | — | оливковая колонка 230 px `color/news` |
| SiteFooter | component | `23:6290` | — | © 2001–2026, ссылки, «1024×768» |

## Фрейм «UI Kit · Forms, feedback & layout» (`29:5117`)

| Компонент | Тип | Node id | Варианты | Свойства |
|---|---|---|---|---|
| Checkbox | set (2) | `29:5131` | State = Unchecked, Checked | `Label#29:0` |
| Slider | component | `29:5135` | — | `Label#29:3`, `Value#29:4` |
| Select | component | `29:5148` | — | `Label#29:5`, `Value#29:6` |
| PasswordField | component | `29:5154` | — | `Label#29:7`, `Hint#29:8` |
| TextArea | component | `29:5163` | — | `Label#29:9` |
| Tab | set (2) | `29:5178` | State = Selected, Default | `Label#29:10` |
| Tabs | component | `29:5179` | — | 3 вложенных Tab: меняй `Label` у каждого, лишний скрой (`visible = false`) |
| Dialog | component | `29:5190` | — | `Title#29:13`, `Description#29:14`; вложенные: IconButton (`icon/x`) и 2 Button — меняй их `Label` и `Variant` |
| Card | component | `29:5213` | — | `Title#29:15`, `Text#29:16` |
| EmptyState | component | `29:5216` | — | `Title#29:17`, `Text#29:18`, `Icon#29:19` swap, `Show action#29:20`; вложенная Button — её `Label` |
| Skeleton | component | `29:5227` | — | 3 полосы |
| LevelBadge | set (4) | `29:5247` | Level = A2, B1, B2, C1 | `Level` |
| SectionTitle | component | `29:5249` | — | `Title#29:21`, `Show action#29:22` |
| Construction | component | `29:5302` | — | «UNDER CONSTRUCTION» |

## Соответствие коду

| Figma | Код |
|---|---|
| Button, IconButton | `src/components/ui/Button.tsx` (`.retro-btn`) |
| TextField, PasswordField, TextArea, Select | `src/components/ui/Field.tsx` (`.retro-input`) |
| Switch, Checkbox, Segmented, Slider, Chip, FavoriteToggle | `src/components/ui/Choice.tsx` |
| Card, CardLink, ListItem, Badge, LevelBadge, Alert, EmptyState, Skeleton, ProgressBar, SectionTitle | `src/components/ui/Display.tsx` |
| Tabs | `src/components/ui/Tabs.tsx` |
| Dialog | `src/components/ui/Dialog.tsx` |
| AnswerOption, QuestionDot, Timer | `src/components/ui/Quiz.tsx` |
| PixelIcon, RetroBadge, Construction, MemeCard | `src/components/retro/RetroBits.tsx` |
| AppHeader, SideMenu, NewsColumn, SiteFooter, PageHeader | `src/components/layout/*` |
