# Небесная лестница

Туда, куда вы смотрите, сама собой ступень за ступенью выстраивается стеклянная лестница на двенадцать блоков.

*Sky Stair* · 15 нод · 17 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 2 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | `b` = `0 -1 0` |
| 3 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 4 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | `scale` = `12` |
| 5 | [Точки: путь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-path) (`shape.path`) | `form` = `shape.line`, `count` = `14` |
| 6 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 7 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#9FE4FF`, `color2` = `#FFFFFF`, `size` = `3.0`, `duration` = `1.0`, `spin` = `3` |
| 8 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 9 | [Фигура: в позиции блоков](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-to-blocks) (`shape.to_blocks`) | — |
| 10 | [Поставить блок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#block-set) (`block.set`) | `block` = `minecraft:glass`, `only_replace_air` = `true` |
| 11 | [Частицы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-particle) (`fx.particle`) | `particle` = `thom:glow`, `color` = `#CFF4FF`, `count` = `4` |
| 12 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.05` |
| 13 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 14 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 15 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#9FE4FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 6 · `then` | 7 · `exec` |
| 7 · `then` | 8 · `exec` |
| 8 · `body` | 10 · `exec` |
| 10 · `then` | 11 · `exec` |
| 11 · `then` | 12 · `exec` |
| 14 · `then` | 15 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `position` | 2 · `a` |
| 2 · `result` | 3 · `a` |
| 1 · `look` | 4 · `a` |
| 4 · `result` | 3 · `b` |
| 2 · `result` | 5 · `from` |
| 3 · `result` | 5 · `to` |
| 5 · `points` | 9 · `points` |
| 9 · `positions` | 8 · `list` |
| 8 · `element` | 10 · `position` |
| 8 · `element` | 11 · `position` |
| 13 · `position` | 15 · `position` |

[← Дорога фонарей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-33) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Хранитель очага →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-35)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
