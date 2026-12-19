# Терновая мантия

Тридцать секунд вас покрывают шипы: каждый удар по вам слабее, а того, кто ударил, хлещет терновник.

*Bramble Mantle* · 9 нод · 8 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#57C84D`, `color2` = `#D6F27A`, `size` = `3.5`, `duration` = `1.2`, `spin` = `3` |
| 3 | [Прикрепить поведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#spell-behaviour) (`spell.behaviour`) | `key` = `bramble_mantle`, `duration` = `30` |
| 4 | [Изменить урон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#spell-set-damage) (`spell.set_damage`) | `change` = `-2` |
| 5 | [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) (`elem.hit`) | `shape` = `point`, `element` = `nature`, `radius` = `1`, `amount` = `3` |
| 6 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 7 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 8 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 9 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#57C84D`, `color2` = `#D6F27A` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `then` | 3 · `exec` |
| 3 · `on_hurt` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 8 · `then` | 9 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 3 · `other` | 6 · `entity` |
| 6 · `center` | 5 · `position` |
| 7 · `position` | 9 · `position` |

[← Обет феникса](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-20) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Поле стража →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-22)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
