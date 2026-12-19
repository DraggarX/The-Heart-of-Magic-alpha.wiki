# Печать ответа

Сорок секунд: первые три раза, когда вас ударят, молния отвечает обидчику и перескакивает на его соседей.

*Riposte Sigil* · 7 нод · 6 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `color` = `#FFF066`, `color2` = `#66E0FF`, `size` = `3.0`, `duration` = `1.0`, `spin` = `3` |
| 3 | [Триггер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#trigger-on) (`trigger.on`) | `event` = `hurt`, `duration` = `40`, `charges` = `3`, `cooldown` = `1`, `filter` = `living`, `color` = `#FFF066` |
| 4 | [Цепная молния](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-chain) (`lightning.chain`) | `amount` = `4`, `jumps` = `3`, `range` = `6` |
| 5 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 6 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 7 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#FFF066`, `color2` = `#66E0FF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 1 · `then` | 2 · `exec` |
| 2 · `then` | 3 · `exec` |
| 3 · `on_trigger` | 4 · `exec` |
| 6 · `then` | 7 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 3 · `other` | 4 · `target` |
| 5 · `position` | 7 · `position` |

[← Покров зеркал](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-24) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Обратная волна →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-26)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
