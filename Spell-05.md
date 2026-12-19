# Громовая сфера

Медленная шаровая молния плывёт вперёд и восемь секунд хлещет всех вокруг.

*Thunder Orb* · 7 нод · 5 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 2 | [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (`anim.gesture`) | `gesture` = `thrust` |
| 3 | [Звук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-sound) (`fx.sound`) | `position` = `eye`, `sound` = `minecraft:entity.lightning_bolt.thunder`, `pitch` = `1.8`, `volume` = `0.5` |
| 4 | [Шаровая молния](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-ball) (`lightning.ball`) | `amount` = `3`, `seconds` = `8` |
| 5 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 6 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 7 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#B266FF`, `color2` = `#FFFFFF` |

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

[← Ледяные иглы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-04) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Каменная пушка →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-06)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
