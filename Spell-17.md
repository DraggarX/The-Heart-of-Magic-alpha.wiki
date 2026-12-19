# Поле суда

Поле суда вокруг вас на десять секунд: каждые полсекунды свет бьёт каждого врага в нём, и чем их больше, тем слабее удар по каждому.

*Judgement Field* · 12 нод · 13 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `raise` |
| 3 | [Создать область](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-area) (`spell.area`) | `mode` = `lasting`, `radius` = `7`, `duration` = `10`, `tick_interval` = `0.5`, `filter` = `enemies_of_caster`, `color` = `#FFF066`, `size` = `1`, `use_follow` = `true` |
| 4 | [Максимум](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-max) (`math.max`) | `b` = `1` |
| 5 | [Разделить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-div) (`math.div`) | `a` = `6` |
| 6 | [Максимум](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-max) (`math.max`) | `b` = `1` |
| 7 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 8 | [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) (`elem.hit`) | `shape` = `point`, `element` = `light`, `radius` = `1` |
| 9 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 10 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 11 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 12 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#FFF066`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `then` | 3 · `exec` |
| 3 · `on_tick` | 7 · `exec` |
| 7 · `body` | 8 · `exec` |
| 11 · `then` | 12 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 3 · `count` | 6 · `a` |
| 6 · `result` | 5 · `b` |
| 5 · `result` | 4 · `a` |
| 3 · `inside` | 7 · `list` |
| 7 · `element` | 9 · `entity` |
| 9 · `center` | 8 · `position` |
| 4 · `result` | 8 · `amount` |
| 10 · `position` | 12 · `position` |

[← Сторожевая мина](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-16) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Призменный бастион →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-18)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
