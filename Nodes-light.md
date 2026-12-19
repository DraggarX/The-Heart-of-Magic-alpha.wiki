# Свет

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Показать

Также здесь: [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (Снаряды, области, лучи), [Вид снаряда](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-appearance) (Снаряды, области, лучи), [Форма снаряда](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-form) (Снаряды, области, лучи), [Луч-объект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-beam) (Снаряды, области, лучи)

### Двигать видимое

<a id="anim-over-time"></a>

#### В течение времени (`anim.over_time`)

_Over Time_

Запускает on_step снова и снова, не останавливая поток; t идёт от 0 до 1. Основа любой своей анимации.

**Выполнение:** вход ▶; выходы ▶ далее (`then`), на шаге (`on_step`), при конце (`on_end`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| длительность, с `duration` | Число | 2 |  |
| интервал, с `tick_interval` | Число | 0.05 |  |
| плавность `easing` | Текст | linear | линейно, разгон, торможение, разгон и торможение, синус, с откатом, упруго, с отскоком, пульс, ping_pong |

**Выходы:**

| Выход | Тип |
|---|---|
| t `t` | Число |
| плавное t `eased` | Число |
| шаг `step` | Число |

**В гримуаре** · [Мальстрём](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-09) · [Маятник клинков](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-14)

<a id="anim-draw"></a>

#### Анимированный рисунок (`anim.draw`)

_Animated Drawing_

Рисует фигуру частицами заданное время: проявление, бегущая часть, пульс, расширение, схлопывание, подъём, падение, волна, мерцание. Вращение (градусы за тик) сочетается с любым режимом.

**Выполнение:** вход ▶; выходы ▶ далее (`then`), при конце (`on_end`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| точки `points` | Список | Ничего: его нужно подключить |  |
| режим `mode` | Текст | static | неподвижно, проявление, бегущая часть, пульс, расширение, схлопывание, подъём, падение, волна, мерцание |
| длительность, с `duration` | Число | 2 |  |
| интервал, с `tick_interval` _(под «ещё»)_ | Число | 0.1 |  |
| плавность `easing` _(под «ещё»)_ | Текст | linear | линейно, разгон, торможение, разгон и торможение, синус, с откатом, упруго, с отскоком, пульс, ping_pong |
| частица `particle` | Текст | minecraft:dust | частица из списка |
| цвет `color` _(под «ещё»)_ | Любое значение | #AA66FF | цвет: палитра или #RRGGBB |
| цвет 2 `color2` _(под «ещё»)_ | Любое значение | #66CCFF | цвет: палитра или #RRGGBB |
| градиент `gradient` _(под «ещё»)_ | Логическое | нет |  |
| размер `size` _(под «ещё»)_ | Число | 0.8 |  |
| опора ◎ `pivot` _(под «ещё»)_ | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| ось → `axis` _(под «ещё»)_ | → Направление: куда, x y z (а не где) | 0 1 0 |  |
| частиц `amount` _(под «ещё»)_ | Число | 1 |  |
| вращение `spin` _(под «ещё»)_ | Число | 0 |  |
| следовать за `follow` _(под «ещё»)_ | Сущность (без провода = заклинатель) | Заклинатель |  |
| следовать `use_follow` _(под «ещё»)_ | Логическое | нет |  |

**В гримуаре** · [Звездопад](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-08) · [Звёздное убежище](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-23)

<a id="anim-move"></a>

#### Плавно переместить (`anim.move`)

_Glide To_

Двигает сущность по прямой с кривой плавности: рывки, притягивание, парящие предметы.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `target` | Сущность (без провода = заклинатель) | Заклинатель |  |
| куда ◎ `to` | ◎ Позиция: место в мире, x y z | 0 0 0 |  |
| длительность, с `duration` | Число | 1 |  |
| плавность `easing` | Текст | linear | линейно, разгон, торможение, разгон и торможение, синус, с откатом, упруго, с отскоком, пульс, ping_pong |

<a id="anim-scale"></a>

#### Анимация размера (`anim.scale`)

_Animate Size_

Плавно увеличивает или уменьшает существо, держит и возвращает обратно. Размеры — множители.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `target` | Сущность (без провода = заклинатель) | Заклинатель |  |
| с размера `from` _(под «ещё»)_ | Число | 1 |  |
| до размера `to` | Число | 2 |  |
| длительность, с `duration` | Число | 1 |  |
| плавность `easing` _(под «ещё»)_ | Текст | linear | линейно, разгон, торможение, разгон и торможение, синус, с откатом, упруго, с отскоком, пульс, ping_pong |
| задержка, с `hold` _(под «ещё»)_ | Число | 5 |  |

<a id="anim-spin"></a>

#### Вращать сущность (`anim.spin`)

_Spin Entity_

Поворачивает сущность на месте.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `target` | Сущность (без провода = заклинатель) | Заклинатель |  |
| градусов в секунду `degrees_per_tick` | Число | 400 |  |
| длительность, с `duration` | Число | 2 |  |

<a id="anim-ease"></a>

#### Кривая плавности (`anim.ease`)

_Easing Curve_

Перестраивает «t» от 0 до 1 по кривой плавности: медленный старт, мягкая остановка, отскок и другие. Подайте растущее 0…1 для плавного движения.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| t `t` | Число | 0.5 |  |
| плавность `easing` | Текст | linear | линейно, разгон, торможение, разгон и торможение, синус, с откатом, упруго, с отскоком, пульс, ping_pong |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Число |

<a id="anim-color-mix"></a>

#### Смешать цвета (`anim.color_mix`)

_Colour Mix_

Цвет между «a» и «b»: при «t» = 0 это «a», при 1 — «b».

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Любое значение | #FF0000 | цвет: палитра или #RRGGBB |
| B `b` | Любое значение | #0000FF | цвет: палитра или #RRGGBB |
| t `t` | Число | 0.5 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Число |

<a id="anim-gesture"></a>

#### Жест (`anim.gesture`)

_Body Gesture_

Проигрывает анимацию тела игрока, её видят все вокруг. Без этого узла заклинание просто выбрасывает жезл вперёд.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `target` | Сущность (без провода = заклинатель) | Заклинатель |  |
| Gesture `gesture` | Текст | cast_staff | cast_staff, cast_sword, cast_axe, cast_bow, cast_tool, выпад проводником, руки вверх, удар о землю, бегущая часть, развести руки, хлопок, притянуть, удержание, остановить |
| цвет `color` | Число | 0 |  |

**В гримуаре** · [Звёздный выстрел](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-02) · [Огненное копьё](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-03) · [Ледяные иглы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-04) · [Громовая сфера](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-05) · [Каменная пушка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-06) · [Солнечный венец](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-07) · [Звездопад](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-08) · [Мальстрём](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-09) · [Небесный приговор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-10) · [Око бездны](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-11) · [Ледяной трон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-12) · [Созвездие охотника](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-13) · [Маятник клинков](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-14) · [Отзвук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-15) · [Поле суда](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-17) · [Призменный бастион](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-18) · [Поле стража](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-22) · [Звёздное убежище](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-23) · [Жатвенная луна](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-30)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
