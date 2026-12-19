# Отзвук

Снаряд, который там, где ударит, раскалывается на три малых, летящих к ближайшим врагам, и каждый из них бьёт ещё раз.

*Echo Bolt* · 16 нод · 22 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `thrust` |
| 3 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `1.5`, `size` = `0.8`, `lifetime` = `4`, `color` = `#66E0FF`, `trail` = `thom:glow` |
| 4 | [Напитать стихией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#elem-imbue) (`elem.imbue`) | `element` = `lightning`, `amount` = `6` |
| 5 | [Часть списка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-slice) (`list.slice`) | `from` = `0`, `count` = `3` |
| 6 | [Сущности в радиусе](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-in-radius) (`ent.in_radius`) | `radius` = `10`, `filter` = `enemies_of_caster` |
| 7 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 8 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 9 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 10 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 11 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `1.2`, `size` = `0.4`, `lifetime` = `2`, `color` = `#B8F4FF`, `trail` = `thom:glow` |
| 12 | [Напитать стихией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#elem-imbue) (`elem.imbue`) | `element` = `lightning`, `amount` = `4` |
| 13 | [Носитель: наведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#carrier-homing) (`carrier.homing`) | `radius` = `12`, `turn` = `360` |
| 14 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 15 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 16 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#66E0FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 3 · `on_expire` | 7 · `exec` |
| 7 · `body` | 11 · `exec` |
| 11 · `then` | 12 · `exec` |
| 12 · `then` | 13 · `exec` |
| 15 · `then` | 16 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 3 · `projectile` | 4 · `entity` |
| 3 · `hit_pos` | 6 · `center` |
| 6 · `entities` | 5 · `list` |
| 5 · `list` | 7 · `list` |
| 7 · `element` | 10 · `entity` |
| 10 · `center` | 9 · `a` |
| 3 · `hit_pos` | 9 · `b` |
| 9 · `result` | 8 · `a` |
| 3 · `hit_pos` | 11 · `origin` |
| 8 · `result` | 11 · `direction` |
| 11 · `projectile` | 12 · `entity` |
| 11 · `projectile` | 13 · `entity` |
| 7 · `element` | 13 · `target` |
| 14 · `position` | 16 · `position` |

[← Маятник клинков](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-14) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Сторожевая мина →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-16)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
