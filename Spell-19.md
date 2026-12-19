# Стеклянный страж

Двадцать секунд: стоит чужой стреле или снаряду приблизиться, со стороны его подлёта встаёт стеклянный щит. Трижды.

*Glass Sentinel* · 12 нод · 15 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Триггер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#trigger-on) (`trigger.on`) | `event` = `projectile_near`, `duration` = `20`, `radius` = `8`, `charges` = `3`, `cooldown` = `0.5`, `color` = `#73D9FF` |
| 3 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 4 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 5 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 6 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 7 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | `scale` = `1.8` |
| 8 | [Создать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-create) (`barrier.create`) | `shape` = `circle`, `diameter` = `5`, `durability` = `18`, `physical` = `true` |
| 9 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#70D7FF`, `color2` = `#FFFFFF`, `size` = `4.0`, `duration` = `0.8`, `spin` = `3` |
| 10 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 11 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 12 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#73D9FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `on_trigger` | 8 · `exec` |
| 8 · `then` | 9 · `exec` |
| 11 · `then` | 12 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 2 · `position` | 5 · `a` |
| 3 · `center` | 5 · `b` |
| 5 · `result` | 4 · `a` |
| 3 · `center` | 6 · `a` |
| 4 · `result` | 7 · `a` |
| 7 · `result` | 6 · `b` |
| 6 · `result` | 8 · `center` |
| 4 · `result` | 8 · `normal` |
| 6 · `result` | 9 · `position` |
| 4 · `result` | 9 · `normal` |
| 10 · `position` | 12 · `position` |

[← Призменный бастион](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-18) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Обет феникса →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-20)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
