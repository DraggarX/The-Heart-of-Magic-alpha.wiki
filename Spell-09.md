# Мальстрём

Там, куда вы смотрите, разверзается водоворот: затягивает всех, кружит и топит в своём колесе.

*Maelstrom* · 10 нод · 10 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `distance` = `40`, `hit_entities` = `false` |
| 2 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 3 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `pull` |
| 4 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#2F7DFF`, `color2` = `#9FD8FF`, `size` = `16.0`, `duration` = `6.0`, `spin` = `3` |
| 5 | [Водоворот](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water#water-whirl) (`water.whirl`) | `radius` = `7`, `seconds` = `6`, `amount` = `1.5` |
| 6 | [В течение времени](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-over-time) (`anim.over_time`) | `duration` = `6`, `tick_interval` = `0.25` |
| 7 | [Вихревая сила](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-vortex) (`force.vortex`) | `radius` = `9`, `spin` = `0.5`, `pull` = `0.18` |
| 8 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 9 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 10 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#2F7DFF`, `color2` = `#9FD8FF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 6 · `exec` |
| 6 · `on_step` | 7 · `exec` |
| 9 · `then` | 10 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `position` | 4 · `position` |
| 1 · `position` | 5 · `position` |
| 1 · `position` | 7 · `center` |
| 8 · `position` | 10 · `position` |

[← Звездопад](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-08) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Небесный приговор →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-10)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
