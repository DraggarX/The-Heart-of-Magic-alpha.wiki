# Обет феникса

Минуту: как только здоровье падает ниже трети, вы восстаёте в огне — исцелены, а враги вокруг отброшены и обожжены.

*Phoenix Vow* · 9 нод · 7 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Триггер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#trigger-on) (`trigger.on`) | `event` = `low_health`, `duration` = `60`, `threshold` = `33`, `color` = `#FF8A3A` |
| 3 | [Лечение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-heal) (`ent.heal`) | `amount` = `10` |
| 4 | [Вспышка экрана](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#anim-flash) (`anim.flash`) | `color` = `#FFB040`, `strength` = `0.5`, `ticks` = `0.5` |
| 5 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#FF6A1F`, `color2` = `#FFE08A`, `size` = `8.0`, `duration` = `1.5`, `spin` = `3` |
| 6 | [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) (`elem.hit`) | `shape` = `ball`, `element` = `fire`, `radius` = `6`, `amount` = `6`, `push` = `1.5`, `filter` = `enemies_of_caster` |
| 7 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 8 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 9 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#FF8A3A`, `color2` = `#FFE08A` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `on_trigger` | 3 · `exec` |
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 6 · `exec` |
| 8 · `then` | 9 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 7 · `position` | 9 · `position` |

[← Стеклянный страж](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-19) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Терновая мантия →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-21)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
