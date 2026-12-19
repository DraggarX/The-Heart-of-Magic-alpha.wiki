# Молния

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Удар

<a id="lightning-chain"></a>

#### Цепная молния (`lightning.chain`)

_Chain Lightning_

Бьёт цель, затем перескакивает на ближайшего ещё не задетого, с каждым прыжком немного слабее. Мокрым достаётся в полтора раза больше.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `target` | Сущность (без провода = заклинатель) | Заклинатель |  |
| урон `amount` | Число | 4 |  |
| прыжки `jumps` | Число | 4 |  |
| дальность `range` | Число | 6 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| попал `hit` | Список |
| кол-во `count` | Число |

**В гримуаре** · [Созвездие охотника](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-13) · [Сторожевая мина](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-16) · [Печать ответа](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-25) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="lightning-ball"></a>

#### Шаровая молния (`lightning.ball`)

_Ball Lightning_

Медленный шар молнии плывёт вперёд и дважды в секунду бьёт всё, что рядом; в конце взрывается. on_end срабатывает там, где он взорвался.

**Выполнение:** вход ▶; выходы ▶ далее (`then`), при конце (`on_end`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| откуда ◎ `origin` | ◎ Позиция: место в мире, x y z | глаза заклинателя |  |
| направление → `direction` | → Направление: куда, x y z (а не где) | куда смотрит заклинатель |  |
| урон `amount` | Число | 3 |  |
| длительность, с `seconds` | Число | 8 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z |
| кол-во `count` | Число |

**В гримуаре** · [Громовая сфера](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-05)

<a id="lightning-arc"></a>

#### Дуга (`lightning.arc`)

_Arc_

Устойчивая дуга между двумя: четыре раза в секунду бьёт всех, кто пересекает линию между ними. Сами концы не задевает.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| от `from` | Сущность (без провода = заклинатель) | Заклинатель |  |
| до `to` | Сущность (без провода = заклинатель) | Заклинатель |  |
| урон `amount` | Число | 2 |  |
| длительность, с `seconds` | Число | 4 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| кол-во `count` | Число |

Также здесь: [Ударить молнией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-lightning) (Существа), [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) (Стихии: общее)

**В гримуаре** · [Поле стража](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-22)


### Заряд

<a id="lightning-overload"></a>

#### Перегрузка (`lightning.overload`)

_Overload_

Все заряженные рядом разом разряжаются: каждый получает удар, тем сильнее, чем больше заряда в нём оставалось, и оглушён.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `center` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 8 |  |
| урон `amount` | Число | 4 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| кол-во `count` | Число |

<a id="lightning-dash"></a>

#### Рывок молнии (`lightning.dash`)

_Bolt Step_

Вы движетесь как разряд: мгновенно на это расстояние вперёд, до первой преграды, поражая всех на пути.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| направление → `direction` | → Направление: куда, x y z (а не где) | куда смотрит заклинатель |  |
| расстояние `distance` | Число | 8 |  |
| урон `amount` | Число | 4 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| попал `hit` | Список |

Также здесь: [Наложить состояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#elem-state) (Огонь), [Усиление на время](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#elem-boost) (Огонь)


### Сильнейшая

<a id="lightning-storm"></a>

#### Гроза (`lightning.storm`)

_Thunderstorm_

Над местом встаёт гроза: каждые несколько мгновений молния с неба находит кого-то там, сначала мокрых. Пожаров не устраивает.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `center` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 16 |  |
| урон `amount` | Число | 8 |  |
| длительность, с `seconds` | Число | 15 |  |

**В гримуаре** · [Небесный приговор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-10)


### Небо и вид

<a id="world-weather"></a>

#### Задать погоду (`world.weather`)

_Set Weather_

Ясно, дождь или гроза на «секунды». Стоит маны по длительности; сервер может это запретить.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| погода `weather` | Текст | clear | ясно, дождь, гроза |
| длительность, с `seconds` | Число | 300 |  |

<a id="anim-flash"></a>

#### Вспышка экрана (`anim.flash`)

_Screen Flash_

Озаряет экран игрока цветом с силой «сила», угасая за «тики».

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `player` | Сущность (без провода = заклинатель) | Заклинатель |  |
| цвет `color` | Любое значение | #FFFFFF | цвет: палитра или #RRGGBB |
| сила `strength` | Число | 0.6 |  |
| время, с `ticks` | Число | 0.5 |  |

**В гримуаре** · [Солнечный венец](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-07) · [Небесный приговор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-10) · [Обет феникса](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-20)

<a id="anim-shake"></a>

#### Тряска камеры (`anim.shake`)

_Camera Shake_

Трясёт камеру игроков рядом, слабее с расстоянием.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 16 |  |
| сила `strength` | Число | 1 |  |
| время, с `ticks` | Число | 1 |  |

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
