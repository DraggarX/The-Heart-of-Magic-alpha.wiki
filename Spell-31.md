# Зелёный пульс

Жизнь расходится от вас кольцом: всё, что растёт в пяти блоках, подрастает на шаг.

*Verdant Pulse* · 11 нод · 10 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 2 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | `b` = `0 -0.5 0` |
| 3 | [Точки: плоская фигура](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-flat) (`shape.flat`) | `form` = `shape.grid`, `radius` = `5`, `spacing` = `1` |
| 4 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 5 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#57C84D`, `color2` = `#D6F27A`, `size` = `10.0`, `duration` = `1.5`, `spin` = `3` |
| 6 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 7 | [Фигура: в позиции блоков](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-to-blocks) (`shape.to_blocks`) | — |
| 8 | [Вырастить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-nature#block-bonemeal) (`block.bonemeal`) | — |
| 9 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 10 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 11 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#57C84D`, `color2` = `#D6F27A` |

## Белые провода

| Откуда | Куда |
|---|---|
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 6 · `exec` |
| 6 · `body` | 8 · `exec` |
| 10 · `then` | 11 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `position` | 2 · `a` |
| 2 · `result` | 3 · `center` |
| 3 · `points` | 7 · `points` |
| 7 · `positions` | 6 · `list` |
| 6 · `element` | 8 · `position` |
| 9 · `position` | 11 · `position` |

[← Жатвенная луна](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-30) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Песнь лесоруба →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-32)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
