# Ледяные иглы

Семь ледяных игл широким веером; каждая мочит и студит того, кого пронзит.

*Frost Needles* · 13 нод · 15 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Направления: веер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-fan) (`shape.fan`) | `angle` = `50`, `count` = `7` |
| 2 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 3 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `spread` |
| 4 | [Звук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-sound) (`fx.sound`) | `position` = `eye`, `sound` = `minecraft:block.glass.break`, `pitch` = `1.8`, `volume` = `0.6` |
| 5 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 6 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `1.6`, `size` = `0.4`, `lifetime` = `2`, `color` = `#9FE4FF`, `trail` = `thom:glow`, `shape` = `shard` |
| 7 | [Форма снаряда](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-form) (`spell.form`) | `form` = `shard`, `color2` = `#FFFFFF`, `spin` = `20` |
| 8 | [Напитать стихией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#elem-imbue) (`elem.imbue`) | `element` = `water`, `amount` = `5` |
| 9 | [Носитель: попадания](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#carrier-hits) (`carrier.hits`) | — |
| 10 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `1` |
| 11 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 12 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 13 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#9FE4FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 5 · `body` | 6 · `exec` |
| 6 · `then` | 7 · `exec` |
| 7 · `then` | 8 · `exec` |
| 8 · `then` | 9 · `exec` |
| 12 · `then` | 13 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `directions` | 5 · `list` |
| 5 · `element` | 6 · `direction` |
| 6 · `projectile` | 7 · `entity` |
| 6 · `projectile` | 8 · `entity` |
| 6 · `projectile` | 9 · `entity` |
| 10 · `out` | 9 · `pierce` |
| 11 · `position` | 13 · `position` |

[← Огненное копьё](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-03) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Громовая сфера →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-05)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
