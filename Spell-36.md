# Идущий по волнам

Дышите под водой, плывите как дельфин и видьте в глубине — для долгого погружения.

*Tidewalker* · 8 нод · 6 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `ring`, `color` = `#67CFCF`, `color2` = `#F5FCFF`, `size` = `3.0`, `duration` = `1.2`, `spin` = `3` |
| 3 | [Жабры](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water#water-breath) (`water.breath`) | `seconds` = `60` |
| 4 | [Наложить эффект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-effect) (`ent.effect`) | `effect` = `minecraft:dolphins_grace`, `seconds` = `30`, `particles` = `false` |
| 5 | [Наложить эффект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-effect) (`ent.effect`) | `effect` = `minecraft:night_vision`, `seconds` = `60`, `particles` = `false` |
| 6 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 7 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 8 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#67CFCF`, `color2` = `#F5FCFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 7 · `then` | 8 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 6 · `position` | 8 · `position` |

[← Хранитель очага](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-35) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Путеводный скачок →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-37)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
