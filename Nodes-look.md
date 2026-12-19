# Вид и звук

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Частицы

<a id="fx-particle"></a>

#### Частицы (`fx.particle`)

_Particles_

Частицы с данными (и minecraft:dust) используют цвет и размер. До 2048 за раз бесплатно, сверх того каждая стоит немного маны.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| частица `particle` | Текст | minecraft:flame | частица из списка |
| цвет `color` | Любое значение | #FFFFFF | цвет: палитра или #RRGGBB |
| размер `size` _(под «ещё»)_ | Число | 1 |  |
| кол-во `count` | Число | 10 |  |
| разброс `spread` _(под «ещё»)_ | Число | 0.3 |  |
| скорость `speed` _(под «ещё»)_ | Число | 0.02 |  |

**В гримуаре** · [Маятник клинков](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-14) · [Песнь лесоруба](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-32) · [Небесная лестница](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-34) · [Благословение кузнеца](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-38)

<a id="fx-line"></a>

#### Линия частиц (`fx.line`)

_Particle Line_

Рисует линию частиц от «от» до «до», «на блок» штук на блок. До 1024 бесплатно, сверх того каждая стоит немного маны.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| откуда ◎ `from` | ◎ Позиция: место в мире, x y z | глаза заклинателя |  |
| куда ◎ `to` | ◎ Позиция: место в мире, x y z | 0 0 0 |  |
| частица `particle` | Текст | minecraft:dust | частица из списка |
| цвет `color` | Любое значение | #FFFFFF | цвет: палитра или #RRGGBB |
| размер `size` _(под «ещё»)_ | Число | 1 |  |
| на блок `per_block` _(под «ещё»)_ | Число | 3 |  |

**В гримуаре** · [Дорога фонарей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-33)

<a id="fx-shape"></a>

#### Частицы по точкам (`fx.shape`)

_Particles At Points_

По частице на точку списка: круги, сферы, руны.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| точки `points` | Список | Ничего: его нужно подключить |  |
| частица `particle` | Текст | minecraft:dust | частица из списка |
| цвет `color` | Любое значение | #FFFFFF | цвет: палитра или #RRGGBB |
| размер `size` | Число | 1 |  |
| скорость `speed` | Число | 0 |  |


### Анимация

Также здесь: [В течение времени](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-over-time) (Свет), [Анимированный рисунок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-draw) (Свет), [Плавно переместить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-move) (Свет), [Анимация размера](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-scale) (Свет), [Вращать сущность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-spin) (Свет), [Кривая плавности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-ease) (Свет)

### Тело и экран

<a id="fx-swing"></a>

#### Взмах рукой (`fx.swing`)

_Swing Arm_

Заставляет сущность взмахнуть рукой, как при ударе.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `entity` | Сущность (без провода = заклинатель) | Заклинатель |  |

Также здесь: [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) (Свет), [Тряска камеры](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#anim-shake) (Молния), [Вспышка экрана](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#anim-flash) (Молния)


### Звук и слова

<a id="fx-sound"></a>

#### Звук (`fx.sound`)

_Play Sound_

Проигрывает звук в точке. Чем громче, тем дальше слышно; до 8 бесплатно, громче стоит маны. Высота меняет тон.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| звук `sound` | Текст | minecraft:entity.evoker.cast_spell | звук из списка |
| громкость `volume` | Число | 1 |  |
| тон `pitch` | Число | 1 |  |

**В гримуаре** · [Звёздный выстрел](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-02) · [Огненное копьё](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-03) · [Ледяные иглы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-04) · [Громовая сфера](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-05)

<a id="fx-message"></a>

#### Сообщение (`fx.message`)

_Message_

Показывает игроку текст: в чате, над панелью предметов или крупным заголовком либо подзаголовком.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `player` | Сущность (без провода = заклинатель) | Заклинатель |  |
| текст `text` | Текст | Hello |  |
| куда `where` | Текст | chat | chat, action_bar, title, subtitle |

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
