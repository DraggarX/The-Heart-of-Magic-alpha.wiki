# Покров зеркал

Вы исчезаете на восемь секунд; на вашем месте остаётся двойник, принимающий удары, и разбегаются три ложных образа.

*Veil of Mirrors* · 8 нод · 6 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#C8A8FF`, `color2` = `#9FE4FF`, `size` = `3.0`, `duration` = `1.0`, `spin` = `3` |
| 3 | [Двойник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-decoy) (`illusion.decoy`) | `seconds` = `8`, `blows` = `6` |
| 4 | [Зеркальные образы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-mirror-images) (`illusion.mirror_images`) | `count` = `3`, `seconds` = `8` |
| 5 | [Невидимость](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-vanish) (`illusion.vanish`) | `seconds` = `8` |
| 6 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 7 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 8 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#C8A8FF`, `color2` = `#9FE4FF` |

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

[← Звёздное убежище](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-23) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Печать ответа →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-25)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
