# Обратная волна

Тридцать секунд: стоит врагу подойти ближе пяти блоков, на него накатывает волна и отбрасывает назад.

*Undertow* · 10 нод · 10 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 2 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 3 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `ring`, `color` = `#2F7DFF`, `color2` = `#9FD8FF`, `size` = `10.0`, `duration` = `1.2`, `spin` = `3` |
| 4 | [Триггер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#trigger-on) (`trigger.on`) | `event` = `entity_near`, `duration` = `30`, `radius` = `5`, `filter` = `enemies_of_caster`, `charges` = `0`, `cooldown` = `1.5`, `color` = `#2F7DFF` |
| 5 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 6 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 7 | [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) (`elem.hit`) | `shape` = `wave`, `element` = `water`, `range` = `7`, `width` = `3`, `amount` = `3` |
| 8 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 9 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 10 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#2F7DFF`, `color2` = `#9FD8FF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 4 · `on_trigger` | 7 · `exec` |
| 9 · `then` | 10 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 4 · `position` | 6 · `a` |
| 1 · `position` | 6 · `b` |
| 6 · `result` | 5 · `a` |
| 1 · `position` | 7 · `from` |
| 5 · `result` | 7 · `direction` |
| 8 · `position` | 10 · `position` |

[← Печать ответа](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-25) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Фонарь рудознатца →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-27)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
