# Созвездие охотника

Находит всех врагов в двадцати блоках; для каждого на кольце над вашей головой рождается звезда и летит к нему, а там, где ударит, молния перескакивает на соседей.

*Hunter's Constellation* · 19 нод · 24 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 2 | [Сущности в радиусе](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-in-radius) (`ent.in_radius`) | `radius` = `20`, `filter` = `enemies_of_caster` |
| 3 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | `b` = `0 1.6 0` |
| 4 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 5 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `raise` |
| 6 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `ring`, `color` = `#B48CFF`, `color2` = `#FFE89A`, `size` = `4.5`, `duration` = `2.0`, `spin` = `3` |
| 7 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 8 | [Умножить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-mul) (`math.mul`) | `b` = `47` |
| 9 | [Точка на орбите](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-orbit-point) (`force.orbit_point`) | `radius` = `1.6` |
| 10 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 11 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 12 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 13 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `1.2`, `size` = `0.5`, `lifetime` = `5`, `color` = `#C8A8FF`, `trail` = `thom:glow`, `shape` = `star` |
| 14 | [Носитель: наведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#carrier-homing) (`carrier.homing`) | `radius` = `30`, `turn` = `300` |
| 15 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.1` |
| 16 | [Цепная молния](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-chain) (`lightning.chain`) | `amount` = `3`, `jumps` = `2`, `range` = `5` |
| 17 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 18 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 19 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#B48CFF`, `color2` = `#FFE89A` |

## Белые провода

| Откуда | Куда |
|---|---|
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 6 · `exec` |
| 6 · `then` | 7 · `exec` |
| 7 · `body` | 13 · `exec` |
| 13 · `then` | 14 · `exec` |
| 14 · `then` | 15 · `exec` |
| 13 · `on_hit_entity` | 16 · `exec` |
| 18 · `then` | 19 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `eyes` | 3 · `a` |
| 3 · `result` | 6 · `position` |
| 2 · `entities` | 7 · `list` |
| 7 · `index` | 8 · `a` |
| 3 · `result` | 9 · `center` |
| 8 · `result` | 9 · `angle` |
| 7 · `element` | 12 · `entity` |
| 12 · `center` | 11 · `a` |
| 9 · `position` | 11 · `b` |
| 11 · `result` | 10 · `a` |
| 9 · `position` | 13 · `origin` |
| 10 · `result` | 13 · `direction` |
| 13 · `projectile` | 14 · `entity` |
| 7 · `element` | 14 · `target` |
| 13 · `other` | 16 · `target` |
| 17 · `position` | 19 · `position` |

[← Ледяной трон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-12) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Маятник клинков →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-14)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
