# Звёздный выстрел

Три звезды веером срываются с руки, и каждая сама находит врага; напитанные светом, вспыхивают там, где ударят.

*Starshot* · 12 нод · 14 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Направления: веер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-fan) (`shape.fan`) | `angle` = `24`, `count` = `3` |
| 2 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 3 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `cast_staff` |
| 4 | [Звук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-sound) (`fx.sound`) | `position` = `eye`, `sound` = `minecraft:block.amethyst_block.chime`, `pitch` = `1.6` |
| 5 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 6 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `1.1`, `size` = `0.6`, `lifetime` = `4`, `color` = `#FFE89A`, `trail` = `thom:glow`, `shape` = `star` |
| 7 | [Форма снаряда](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-form) (`spell.form`) | `form` = `star`, `color2` = `#FFFFFF`, `spin` = `12`, `pulse` = `0.15` |
| 8 | [Напитать стихией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#elem-imbue) (`elem.imbue`) | `element` = `light`, `amount` = `6` |
| 9 | [Носитель: наведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#carrier-homing) (`carrier.homing`) | `radius` = `24`, `turn` = `240` |
| 10 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 11 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 12 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#FFE89A`, `color2` = `#FFFFFF` |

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
| 11 · `then` | 12 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 1 · `directions` | 5 · `list` |
| 5 · `element` | 6 · `direction` |
| 6 · `projectile` | 7 · `entity` |
| 6 · `projectile` | 8 · `entity` |
| 6 · `projectile` | 9 · `entity` |
| 10 · `position` | 12 · `position` |

[← Защитный покров](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-01) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Огненное копьё →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-03)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
