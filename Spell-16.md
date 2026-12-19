# Сторожевая мина

Бросьте мину: она ляжет там, где упадёт, и двадцать секунд взрывается под каждым врагом, ступившим в её круг, и пускает молнию по его соседям.

*Sentinel Mine* · 11 нод · 13 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `0.9`, `size` = `0.6`, `lifetime` = `3`, `color` = `#FF8A3A`, `trail` = `thom:glow` |
| 3 | [Носитель: полёт](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#carrier-motion) (`carrier.motion`) | — |
| 4 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.04` |
| 5 | [Создать область](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-area) (`spell.area`) | `mode` = `lasting`, `radius` = `3.5`, `duration` = `20`, `filter` = `enemies_of_caster`, `color` = `#FF8A3A`, `size` = `1` |
| 6 | [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) (`elem.hit`) | `shape` = `ball`, `element` = `fire`, `radius` = `2.5`, `amount` = `5` |
| 7 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 8 | [Цепная молния](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-chain) (`lightning.chain`) | `amount` = `3`, `jumps` = `2`, `range` = `6` |
| 9 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 10 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 11 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#FF8A3A`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `then` | 3 · `exec` |
| 2 · `on_hit_block` | 5 · `exec` |
| 5 · `on_enter` | 6 · `exec` |
| 6 · `then` | 8 · `exec` |
| 10 · `then` | 11 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 2 · `projectile` | 3 · `entity` |
| 4 · `out` | 3 · `gravity` |
| 2 · `hit_pos` | 5 · `origin` |
| 5 · `other` | 7 · `entity` |
| 7 · `position` | 6 · `position` |
| 5 · `other` | 8 · `target` |
| 9 · `position` | 11 · `position` |

[← Отзвук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-15) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Поле суда →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-17)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
