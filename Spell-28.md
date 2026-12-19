# Певец жил

С проводником из кирки наведитесь на руду — вся жила выйдет разом.

*Vein Singer* · 8 нод · 9 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `distance` = `7`, `hit_entities` = `false` |
| 2 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#B2CFEB`, `color2` = `#F7FCFF`, `size` = `1.6`, `duration` = `0.8`, `spin` = `3` |
| 3 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 4 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 5 | [Выработка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-tools#tool-mine) (`tool.mine`) | `mode` = `vein` |
| 6 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 7 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 8 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#B2CFEB`, `color2` = `#F7FCFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 3 · `then` | 4 · `exec` |
| 4 · `true` | 2 · `exec` |
| 2 · `then` | 5 · `exec` |
| 7 · `then` | 8 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `hit` | 4 · `condition` |
| 1 · `position` | 2 · `position` |
| 1 · `normal` | 2 · `normal` |
| 1 · `block_pos` | 5 · `position` |
| 6 · `position` | 8 · `position` |

[← Фонарь рудознатца](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-27) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Ткач туннелей →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-29)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
