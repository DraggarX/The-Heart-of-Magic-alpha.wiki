# Попутный порыв

Порыв подбрасывает вас вверх и вперёд и даёт мягко опуститься.

*Skyward Gust* · 10 нод · 8 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 2 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | `b` = `0 0.8 0` |
| 3 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | `scale` = `1.1` |
| 4 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 5 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `ring`, `color` = `#D9EEFF`, `color2` = `#FFFFFF`, `size` = `3.0`, `duration` = `0.8`, `spin` = `3` |
| 6 | [Наложить эффект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-effect) (`ent.effect`) | `effect` = `minecraft:slow_falling`, `seconds` = `4`, `particles` = `false` |
| 7 | [Скорость](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#ent-velocity) (`ent.velocity`) | `mode` = `ent.add_velocity` |
| 8 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 9 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 10 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#D9EEFF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 6 · `exec` |
| 6 · `then` | 7 · `exec` |
| 9 · `then` | 10 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `look` | 3 · `a` |
| 3 · `result` | 2 · `a` |
| 2 · `result` | 7 · `velocity` |
| 8 · `position` | 10 · `position` |

[← Сухая земля](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-39) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Звёздная охота →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
