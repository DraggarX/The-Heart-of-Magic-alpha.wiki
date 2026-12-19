# Сухая земля

Вытягивает воду из земли вокруг вас на четыре блока.

*Dry Ground* · 6 нод · 4 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Осушить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water#water-drain) (`water.drain`) | `radius` = `4` |
| 3 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `ring`, `color` = `#419CC2`, `color2` = `#D9FFFF`, `size` = `8.0`, `duration` = `1.0`, `spin` = `3` |
| 4 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 5 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 6 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#419CC2`, `color2` = `#D9FFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `then` | 3 · `exec` |
| 5 · `then` | 6 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 4 · `position` | 6 · `position` |

[← Благословение кузнеца](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-38) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Попутный порыв →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-40)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
