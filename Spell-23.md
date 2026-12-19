# Звёздное убежище

Купол из звёзд, который не пропускает чужую магию; внутри него двенадцать секунд вас и ваших друзей понемногу лечит.

*Starlit Sanctuary* · 12 нод · 14 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 2 | [Точки: объёмная фигура](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-solid) (`shape.solid`) | `form` = `shape.dome`, `radius` = `8`, `count` = `220` |
| 3 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 4 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `raise` |
| 5 | [Анимированный рисунок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-draw) (`anim.draw`) | `mode` = `reveal`, `duration` = `1.5`, `particle` = `thom:glow`, `color` = `#B266FF`, `color2` = `#FFFFFF`, `gradient` = `true` |
| 6 | [Создать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-create) (`barrier.create`) | `shape` = `dome`, `diameter` = `16`, `arc` = `180`, `durability` = `40` |
| 7 | [Создать область](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-area) (`spell.area`) | `mode` = `lasting`, `radius` = `8`, `duration` = `12`, `tick_interval` = `1`, `filter` = `players`, `hit_caster` = `true`, `color` = `#B266FF`, `size` = `1` |
| 8 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 9 | [Лечение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-heal) (`ent.heal`) | `amount` = `1.5` |
| 10 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 11 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 12 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#B266FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 6 · `exec` |
| 6 · `then` | 7 · `exec` |
| 7 · `on_tick` | 8 · `exec` |
| 8 · `body` | 9 · `exec` |
| 11 · `then` | 12 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `position` | 2 · `center` |
| 2 · `points` | 5 · `points` |
| 1 · `position` | 6 · `center` |
| 1 · `position` | 7 · `origin` |
| 7 · `inside` | 8 · `list` |
| 8 · `element` | 9 · `target` |
| 10 · `position` | 12 · `position` |

[← Поле стража](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-22) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Покров зеркал →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-24)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
