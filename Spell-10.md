# Небесный приговор

Над местом, куда вы смотрите, раскрывается огромный круг суда; через миг над ним разражается гроза.

*Heaven's Verdict* · 10 нод · 9 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `distance` = `60`, `hit_entities` = `false` |
| 2 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 3 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `raise` |
| 4 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#FFF066`, `color2` = `#9FB8FF`, `size` = `32.0`, `duration` = `7.0`, `spin` = `3` |
| 5 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `1` |
| 6 | [Вспышка экрана](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#anim-flash) (`anim.flash`) | `color` = `#FFFFFF`, `strength` = `0.45`, `ticks` = `0.3` |
| 7 | [Гроза](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-storm) (`lightning.storm`) | `radius` = `16`, `amount` = `6`, `seconds` = `6` |
| 8 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 9 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 10 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#FFF066`, `color2` = `#9FB8FF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 6 · `exec` |
| 6 · `then` | 7 · `exec` |
| 9 · `then` | 10 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `position` | 4 · `position` |
| 1 · `position` | 7 · `center` |
| 8 · `position` | 10 · `position` |

[← Мальстрём](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-09) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Око бездны →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-11)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
