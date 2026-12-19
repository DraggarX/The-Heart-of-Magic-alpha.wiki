# Маятник клинков

Три секунды вокруг вас кружат два клинка света и режут каждого врага, мимо которого проходят.

*Blade Pendulum* · 17 нод · 19 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 2 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 3 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `spread` |
| 4 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#E8F0FF`, `color2` = `#9FB8FF`, `size` = `6.0`, `duration` = `3.0`, `spin` = `3` |
| 5 | [В течение времени](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-over-time) (`anim.over_time`) | `duration` = `3`, `tick_interval` = `0.1` |
| 6 | [Умножить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-mul) (`math.mul`) | `b` = `900` |
| 7 | [Сложить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-add) (`math.add`) | `b` = `0` |
| 8 | [Точка на орбите](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-orbit-point) (`force.orbit_point`) | `radius` = `3` |
| 9 | [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) (`elem.hit`) | `shape` = `ball`, `element` = `light`, `radius` = `1.3`, `amount` = `2`, `filter` = `enemies_of_caster` |
| 10 | [Частицы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-particle) (`fx.particle`) | `particle` = `thom:glow`, `color` = `#FFFFFF`, `count` = `3` |
| 11 | [Сложить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-add) (`math.add`) | `b` = `180` |
| 12 | [Точка на орбите](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-orbit-point) (`force.orbit_point`) | `radius` = `3` |
| 13 | [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) (`elem.hit`) | `shape` = `ball`, `element` = `light`, `radius` = `1.3`, `amount` = `2`, `filter` = `enemies_of_caster` |
| 14 | [Частицы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-particle) (`fx.particle`) | `particle` = `thom:glow`, `color` = `#FFFFFF`, `count` = `3` |
| 15 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 16 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 17 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#E8F0FF`, `color2` = `#9FB8FF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 9 · `then` | 10 · `exec` |
| 5 · `on_step` | 13 · `exec` |
| 13 · `then` | 14 · `exec` |
| 16 · `then` | 17 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 5 · `t` | 6 · `a` |
| 6 · `result` | 7 · `a` |
| 1 · `center` | 8 · `center` |
| 7 · `result` | 8 · `angle` |
| 8 · `position` | 9 · `position` |
| 8 · `position` | 10 · `position` |
| 6 · `result` | 11 · `a` |
| 1 · `center` | 12 · `center` |
| 11 · `result` | 12 · `angle` |
| 12 · `position` | 13 · `position` |
| 12 · `position` | 14 · `position` |
| 15 · `position` | 17 · `position` |

[← Созвездие охотника](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-13) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Отзвук →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-15)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
