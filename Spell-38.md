# Благословение кузнеца

Чинит большую часть износа того, что у вас в руке, в золотом сиянии.

*Smith's Blessing* · 7 нод · 5 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Починить предмет в руке](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-items#item-repair) (`item.repair`) | `amount` = `30` |
| 3 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#E8C060`, `color2` = `#FFF4C8`, `size` = `2.5`, `duration` = `1.0`, `spin` = `3` |
| 4 | [Частицы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-particle) (`fx.particle`) | `position` = `eye`, `particle` = `thom:glow`, `color` = `#FFD27A`, `count` = `18` |
| 5 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 6 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 7 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#E8C060`, `color2` = `#FFF4C8` |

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

[← Путеводный скачок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-37) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Сухая земля →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-39)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
