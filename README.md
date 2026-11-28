# R&W Prep design plugins

Скилл для Claude Code: сборка макетов в Figma на ретро дизайн-системе **R&W Prep**
(PWA для подготовки к IELTS Academic Reading и Writing, стиль сайтов начала 2000-х).

Внутри: правила системы, каталог компонентов с node id, цветовые токены и текстовые стили,
иконки, карта экранов. Figma-файл: `7TTDvRQxGDcCCQ276lwL1p`.

## Установка

    /plugin marketplace add dn126/rw-prep-design
    /plugin install rw-prep@rw-prep-design

После установки перезапустите Claude Code. Скилл `rw-prep-figma` срабатывает сам, когда речь идёт
о сборке экрана R&W Prep, выборе компонента, цвета или иконки. Для работы с файлом нужен подключённый
Figma MCP (`claude mcp add --transport http figma https://mcp.figma.com/mcp`).

## Обновление

    /plugin marketplace update rw-prep-design
    /plugin update rw-prep@rw-prep-design

## Структура

```
.claude-plugin/marketplace.json        каталог плагинов
plugins/rw-prep/.claude-plugin/plugin.json
plugins/rw-prep/skills/rw-prep-figma/
├── SKILL.md                           правила и каталог «что когда брать»
└── references/
    ├── keys.md                        компоненты, варианты, свойства
    ├── tokens.md                      переменные и текстовые стили
    ├── icons.md                       lucide и пиксельные иконки
    ├── screens.md                     экраны и маршруты
    └── changelog.md                   история версий
```

Новая версия: правка → поднять `version` в `plugin.json` и в начале `description` в SKILL.md →
запись в `changelog.md` → коммит и пуш.
