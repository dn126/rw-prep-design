# Компоненты R&W Prep

Файл `7TTDvRQxGDcCCQ276lwL1p`, страница **UI Kit** (node `0:1`). Библиотека не опубликована (тариф Starter),
поэтому компоненты берутся по **node id** внутри этого файла:

```js
const set = await figma.getNodeByIdAsync('5:90');
const variant = set.children.find(c => c.name === 'Variant=Primary, State=Default');
const btn = variant.createInstance();
btn.setProperties({ 'Label#5:0': 'Бастау', 'Show icon#5:9': false });
```

Ключи свойств содержат суффикс (`Label#5:0`). У новых компонентов (29:…) суффикс не записан —
ищи ключ по префиксу: `Object.keys(inst.componentProperties).find(k => k.split('#')[0] === 'Title')`.

## Фрейм «UI Kit · Core components» (`5:2`)

| Компонент | Тип | Node id | Варианты | Свойства |
|---|---|---|---|---|
| Logo/Mark | component | `5:24` | — | — |
| Logo/Full | component | `5:26` | — | — |
| Button | set (8) | `5:90` | Variant = Primary, Secondary, Ghost, Danger × State = Default, Disabled | `Label#5:0` text, `Show icon#5:9` bool, `Icon#5:18` swap |
| IconButton | component | `5:94` | — | иконка внутри, 48 × 48 |
| Badge | set (6) | `5:113` | Tone = Neutral, Primary, Success, Error, Warning, Accent | `Label#5:28` text |
| Chip | set (2) | `5:125` | pressed / default | — |
| Switch | set (2) | `5:137` | off / on | — |
| Segmented option | set (2) | `5:149` | selected / default | текст |
| TextField | set (3) | `6:63` | State = Default, Focus, Error | `Label#6:0`, `Value#6:4` |
| AnswerOption | set (5) | `6:110` | default, selected, correct, wrong, missed | — |
| QuestionDot | set (6) | `6:126` | состояния навигатора | — |
| Timer | set (2) | `6:140` | обычный / предупреждение (5 мин) | текст времени |
| Alert | set (4) | `6:175` | Tone = Info, Success, Warning, Error | `Title#6:30`, `Text#6:35` |
| ProgressBar | component | `6:179` | — | — |
| AppHeader | component | `7:316` | — | логотип + звёзды, линия 3 px снизу |
| PageHeader | component | `7:345` | — | `Title#7:6`, `Subtitle#7:7`, `Show back#7:8` |
| FavoriteToggle | set (2) | `7:364` | off / on | — |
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
| Checkbox | set (2) | `29:5131` | State = Unchecked, Checked | Label |
| Slider | component | `29:5135` | — | Label, Value |
| Select | component | `29:5148` | — | Label, Value |
| PasswordField | component | `29:5154` | — | Label, Hint |
| TextArea | component | `29:5163` | — | Label |
| Tab | set (2) | `29:5178` | State = Selected, Default | Label |
| Tabs | component | `29:5179` | — | 3 инстанса Tab |
| Dialog | component | `29:5190` | — | Title, Description; кнопки Primary + Danger внутри |
| Card | component | `29:5213` | — | Title, Text |
| EmptyState | component | `29:5216` | — | Title, Text, Icon swap, Show action |
| Skeleton | component | `29:5227` | — | 3 полосы |
| LevelBadge | set (4) | `29:5247` | Level = A2, B1, B2, C1 | — |
| SectionTitle | component | `29:5249` | — | Title, Show action |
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
