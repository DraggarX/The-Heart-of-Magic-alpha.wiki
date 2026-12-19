# Дорога фонарей

Факелы сами встают по земле от вас до того места, куда вы смотрите, по одному на каждые три блока.

*Lantern Road* · 12 нод · 13 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 2 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `distance` = `32`, `hit_entities` = `false` |
| 3 | [Точки: путь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-path) (`shape.path`) | `form` = `shape.line`, `count` = `10` |
| 4 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 5 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 6 | [Линия частиц](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-line) (`fx.line`) | `particle` = `thom:glow`, `color` = `#FFD27A` |
| 7 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 8 | [Высота поверхности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-surface) (`world.surface`) | — |
| 9 | [Поставить блок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#block-set) (`block.set`) | `block` = `minecraft:torch`, `only_replace_air` = `true` |
| 10 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 11 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 12 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#FFD27A`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 4 · `then` | 5 · `exec` |
| 5 · `true` | 6 · `exec` |
| 6 · `then` | 7 · `exec` |
| 7 · `body` | 9 · `exec` |
| 11 · `then` | 12 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `position` | 3 · `from` |
| 2 · `position` | 3 · `to` |
| 2 · `hit` | 5 · `condition` |
| 2 · `position` | 6 · `to` |
| 3 · `points` | 7 · `list` |
| 7 · `element` | 8 · `position` |
| 8 · `position` | 9 · `position` |
| 10 · `position` | 12 · `position` |

[← Песнь лесоруба](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-32) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Небесная лестница →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-34)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
