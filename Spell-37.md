# Путеводный скачок

Мгновенно на четырнадцать блоков по взгляду, с кругом там, где ушли, и там, где вышли, и мягким приземлением.

*Wayfinder* · 9 нод · 8 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 2 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 3 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#4B3BFF`, `color2` = `#9CF5FF`, `size` = `4.0`, `duration` = `1.2`, `spin` = `3` |
| 4 | [Скачок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-space#space-blink) (`space.blink`) | `distance` = `14` |
| 5 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#9CF5FF`, `color2` = `#4B3BFF`, `size` = `4.0`, `duration` = `1.2`, `spin` = `3` |
| 6 | [Наложить эффект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-effect) (`ent.effect`) | `effect` = `minecraft:slow_falling`, `seconds` = `3`, `particles` = `false` |
| 7 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 8 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 9 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#4B3BFF`, `color2` = `#9CF5FF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 6 · `exec` |
| 8 · `then` | 9 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `position` | 3 · `position` |
| 4 · `position` | 5 · `position` |
| 7 · `position` | 9 · `position` |

[← Идущий по волнам](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-36) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Благословение кузнеца →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-38)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
