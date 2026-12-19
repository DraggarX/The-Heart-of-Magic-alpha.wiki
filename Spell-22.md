# Поле стража

Поле идёт с вами пятнадцать секунд: врагов внутри замедляет и шаг за шагом выталкивает, а каждого вошедшего встречает молния.

*Warden Field* · 11 нод · 13 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 2 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 3 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `spread` |
| 4 | [Создать область](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-area) (`spell.area`) | `mode` = `lasting`, `radius` = `5`, `duration` = `15`, `tick_interval` = `0.5`, `filter` = `enemies_of_caster`, `color` = `#7FB8FF`, `size` = `1`, `use_follow` = `true` |
| 5 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 6 | [Наложить эффект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-effect) (`ent.effect`) | `effect` = `minecraft:slowness`, `seconds` = `1`, `level` = `2`, `particles` = `false` |
| 7 | [Отбросить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#ent-knockback) (`ent.knockback`) | `strength` = `0.6` |
| 8 | [Дуга](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-arc) (`lightning.arc`) | `amount` = `3`, `seconds` = `0.5` |
| 9 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 10 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 11 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#7FB8FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 2 · `then` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 4 · `on_tick` | 5 · `exec` |
| 5 · `body` | 6 · `exec` |
| 6 · `then` | 7 · `exec` |
| 4 · `on_enter` | 8 · `exec` |
| 10 · `then` | 11 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 4 · `inside` | 5 · `list` |
| 5 · `element` | 6 · `target` |
| 5 · `element` | 7 · `target` |
| 1 · `position` | 7 · `from` |
| 4 · `other` | 8 · `to` |
| 9 · `position` | 11 · `position` |

[← Терновая мантия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-21) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Звёздное убежище →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-23)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
