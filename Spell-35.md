# Хранитель очага

Лечит вас, гасит огонь и ещё какое-то время восстанавливает, в круге тёплого света.

*Hearthkeeper* · 9 нод · 7 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#FFB86A`, `color2` = `#FFF4D6`, `size` = `3.5`, `duration` = `1.5`, `spin` = `3` |
| 3 | [Лечение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-heal) (`ent.heal`) | `amount` = `6` |
| 4 | [Потушить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-extinguish) (`ent.extinguish`) | — |
| 5 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `1` |
| 6 | [Лечение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-heal) (`ent.heal`) | `amount` = `4` |
| 7 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 8 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 9 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#FFB86A`, `color2` = `#FFF4D6` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 6 · `exec` |
| 8 · `then` | 9 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 7 · `position` | 9 · `position` |

[← Небесная лестница](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-34) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Идущий по волнам →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-36)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
