# Жатвенная луна

С проводником из мотыги собирает всё зрелое в шести блоках и засевает снова, под золотой луной, начертанной на поле.

*Harvest Moon* · 7 нод · 5 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `spread` |
| 3 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#E0A72F`, `color2` = `#FFF4AE`, `size` = `13.0`, `duration` = `1.5`, `spin` = `3` |
| 4 | [Жатва](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-tools#tool-harvest) (`tool.harvest`) | `radius` = `6`, `replant` = `true` |
| 5 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 6 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 7 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#E0A72F`, `color2` = `#FFF4AE` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 6 · `then` | 7 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 5 · `position` | 7 · `position` |

[← Ткач туннелей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-29) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Зелёный пульс →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-31)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
