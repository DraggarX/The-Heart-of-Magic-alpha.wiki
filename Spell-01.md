# Защитный покров

Шесть защитных HP на сорок пять секунд. Когда урон разбивает покров, за дополнительную ману срабатывает небольшое лечение.

*Vital Ward* · 7 нод · 5 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Создать защитный покров](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#ward-create) (`ward.create`) | `strength` = `6`, `seconds` = `45` |
| 3 | [При разрушении покрова](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-ward-break) (`event.ward_break`) | — |
| 4 | [Лечение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-heal) (`ent.heal`) | `amount` = `2` |
| 5 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 6 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 7 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#B266FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 3 · `then` | 4 · `exec` |
| 6 · `then` | 7 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 3 · `target` | 4 · `target` |
| 5 · `position` | 7 · `position` |

[Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Звёздный выстрел →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-02)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
