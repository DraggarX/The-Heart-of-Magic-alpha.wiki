# Песнь лесоруба

С проводником из топора наведитесь на ствол — всё дерево падает в вихре зелёного света.

*Woodcutter's Hymn* · 8 нод · 8 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `distance` = `7`, `hit_entities` = `false` |
| 2 | [Частицы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-particle) (`fx.particle`) | `particle` = `thom:glow`, `color` = `#7FD86A`, `count` = `24` |
| 3 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 4 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 5 | [Срубить дерево](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-tools#tool-fell) (`tool.fell`) | — |
| 6 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 7 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 8 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#7FD86A`, `color2` = `#FFFFFF` |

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
| 1 · `block_pos` | 5 · `position` |
| 6 · `position` | 8 · `position` |

[← Зелёный пульс](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-31) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Дорога фонарей →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-33)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
