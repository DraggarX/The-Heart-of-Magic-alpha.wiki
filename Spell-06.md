# Каменная пушка

Камень, брошенный силой: проламывает строй врагов и оставляет воронку там, где упадёт.

*Boulder Cannon* · 8 нод · 8 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `slam` |
| 3 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `1.8`, `size` = `1.2`, `lifetime` = `4`, `color` = `#8A6A3F` |
| 4 | [Напитать стихией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#elem-imbue) (`elem.imbue`) | `element` = `earth`, `amount` = `0` |
| 5 | [Кинетический удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#earth-kinetic) (`earth.kinetic`) | `power` = `1.2` |
| 6 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 7 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 8 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#8A6A3F`, `color2` = `#FFFFFF` |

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
| 3 · `projectile` | 4 · `entity` |
| 3 · `projectile` | 5 · `projectile` |
| 6 · `position` | 8 · `position` |

[← Громовая сфера](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-05) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Солнечный венец →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-07)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
