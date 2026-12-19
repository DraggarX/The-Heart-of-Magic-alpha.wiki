# Огненное копьё

Огненное копьё стремительно летит туда, куда вы смотрите; там, где ударит, земля вспыхивает и недолго горит.

*Ember Lance* · 11 нод · 13 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `thrust` |
| 3 | [Звук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-sound) (`fx.sound`) | `position` = `eye`, `sound` = `minecraft:entity.blaze.shoot`, `pitch` = `1.3` |
| 4 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `2.2`, `size` = `0.9`, `lifetime` = `3`, `color` = `#FF7A2A`, `trail` = `thom:glow`, `shape` = `spear` |
| 5 | [Форма снаряда](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-form) (`spell.form`) | `form` = `spear`, `color2` = `#FFE08A`, `spin` = `0`, `pulse` = `0.1` |
| 6 | [Напитать стихией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#elem-imbue) (`elem.imbue`) | `element` = `fire`, `amount` = `12` |
| 7 | [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) (`elem.hit`) | `shape` = `ball`, `element` = `fire`, `radius` = `2.5`, `amount` = `4` |
| 8 | [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) (`elem.hit`) | `shape` = `area`, `element` = `fire`, `radius` = `2.5`, `seconds` = `3`, `amount` = `1` |
| 9 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 10 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 11 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#FF7A2A`, `color2` = `#FFE08A` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 6 · `exec` |
| 4 · `on_hit_block` | 7 · `exec` |
| 7 · `then` | 8 · `exec` |
| 10 · `then` | 11 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 4 · `projectile` | 5 · `entity` |
| 4 · `projectile` | 6 · `entity` |
| 4 · `hit_pos` | 7 · `position` |
| 4 · `hit_pos` | 8 · `position` |
| 9 · `position` | 11 · `position` |

[← Звёздный выстрел](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-02) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Ледяные иглы →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-04)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
