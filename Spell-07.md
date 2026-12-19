# Солнечный венец

Над местом, куда вы смотрите, восходит солнце в огненном венце, начертанном на земле, и жжёт всё под собой.

*Solar Crown* · 10 нод · 10 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `distance` = `48`, `hit_entities` = `false` |
| 2 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 3 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `raise` |
| 4 | [Вспышка экрана](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#anim-flash) (`anim.flash`) | `color` = `#FFD24A`, `strength` = `0.3`, `ticks` = `0.5` |
| 5 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#FF6A1F`, `color2` = `#FFD24A`, `size` = `22.0`, `duration` = `6.0`, `spin` = `3` |
| 6 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `ring`, `color` = `#FFD24A`, `color2` = `#FF6A1F`, `size` = `30.0`, `duration` = `6.0`, `spin` = `3` |
| 7 | [Второе солнце](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-sun) (`fire.sun`) | `radius` = `1.2`, `seconds` = `5` |
| 8 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 9 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 10 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#FFD24A`, `color2` = `#FFD24A` |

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
| 1 · `position` | 5 · `position` |
| 1 · `position` | 6 · `position` |
| 1 · `position` | 7 · `position` |
| 8 · `position` | 10 · `position` |

[← Каменная пушка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-06) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Звездопад →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-08)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
