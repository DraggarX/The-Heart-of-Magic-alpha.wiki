# Звездопад

Там, куда вы смотрите, на земле проступает великая звезда, и вокруг неё одна за другой падают двенадцать метеоров.

*Starfall Sanctum* · 16 нод · 16 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `distance` = `60`, `hit_entities` = `false` |
| 2 | [Точки: плоская фигура](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-flat) (`shape.flat`) | `form` = `shape.star`, `radius` = `14`, `rays` = `5`, `inner` = `0.4`, `per_side` = `12` |
| 3 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 4 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `raise` |
| 5 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#FFE08A`, `color2` = `#B48CFF`, `size` = `30.0`, `duration` = `7.0`, `spin` = `3` |
| 6 | [Анимированный рисунок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-draw) (`anim.draw`) | `mode` = `reveal`, `duration` = `2`, `particle` = `thom:glow`, `color` = `#FFE08A`, `color2` = `#B48CFF`, `gradient` = `true` |
| 7 | [Повторить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-repeat) (`flow.repeat`) | `count` = `12` |
| 8 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 9 | [Создать вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-make) (`vec.make`) | `y` = `0` |
| 10 | [Случайное число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-random) (`math.random`) | `min` = `-9`, `max` = `9` |
| 11 | [Случайное число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-random) (`math.random`) | `min` = `-9`, `max` = `9` |
| 12 | [Метеор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-meteor) (`fire.meteor`) | `power` = `1.6`, `delay` = `0.6` |
| 13 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.25` |
| 14 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 15 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 16 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#FFE08A`, `color2` = `#B48CFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 6 · `exec` |
| 6 · `then` | 7 · `exec` |
| 7 · `body` | 12 · `exec` |
| 12 · `then` | 13 · `exec` |
| 15 · `then` | 16 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `position` | 2 · `center` |
| 1 · `position` | 5 · `position` |
| 2 · `points` | 6 · `points` |
| 1 · `position` | 8 · `a` |
| 10 · `result` | 9 · `x` |
| 11 · `result` | 9 · `z` |
| 9 · `vector` | 8 · `b` |
| 8 · `result` | 12 · `position` |
| 14 · `position` | 16 · `position` |

[← Солнечный венец](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-07) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Мальстрём →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-09)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
