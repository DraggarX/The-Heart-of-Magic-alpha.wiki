# Векторы

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Создать

<a id="vec-make"></a>

#### Создать вектор (`vec.make`)

_Make Vector_

Собирает вектор или точку из X, Y и Z.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| X `x` | Число | 0 |  |
| Y `y` | Число | 0 |  |
| Z `z` | Число | 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| вектор `vector` | Вектор x y z: позиция или направление — смотря как его используют |

**В гримуаре** · [Звездопад](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-08) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42)

<a id="vec-break"></a>

#### Разобрать вектор (`vec.break`)

_Break Vector_

Раскладывает вектор на X, Y и Z.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| вектор `vector` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| X `x` | Число |
| Y `y` | Число |
| Z `z` | Число |

**В гримуаре** · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42)

<a id="vec-from-angles"></a>

#### Направление из углов (`vec.from_angles`)

_Direction From Angles_

Единичное направление из рыскания и тангажа в градусах, как их считает Minecraft: тангаж −90 — прямо вверх.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| рыскание `yaw` | Число | 0 |  |
| тон `pitch` | Число | 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

<a id="vec-random"></a>

#### Случайное направление (`vec.random`)

_Random Direction_

Направление длины 1 в случайную сторону; при каждом чтении новое.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

<a id="vec-block-center"></a>

#### Центр блока (`vec.block_center`)

_Block Center_

Центр блока, в котором лежит точка.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `pos` | ◎ Позиция: место в мире, x y z | 0 0 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

<a id="vec-point-along"></a>

#### Точка на луче (`vec.point_along`)

_Point Along Ray_

Точка на расстоянии «расстояние» от «начала» по «направлению»: из глаз по взгляду — место перед вами.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| откуда ◎ `origin` | ◎ Позиция: место в мире, x y z | глаза заклинателя |  |
| направление → `direction` | → Направление: куда, x y z (а не где) | куда смотрит заклинатель |  |
| расстояние `distance` | Число | 5 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

**В гримуаре** · [Призменный бастион](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-18)


### Вычислить

<a id="vec-add"></a>

#### Сумма векторов (`vec.add`)

_Vector Add_

a + b. Прибавив смещение к точке, вы её сдвинете.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |
| B `b` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

**В гримуаре** · [Звездопад](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-08) · [Око бездны](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-11) · [Созвездие охотника](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-13) · [Стеклянный страж](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-19) · [Зелёный пульс](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-31) · [Небесная лестница](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-34) · [Попутный порыв](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-40) · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="vec-sub"></a>

#### Разность векторов (`vec.sub`)

_Vector Subtract_

a − b. Цель минус начало даёт направление от начала к цели.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |
| B `b` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

**В гримуаре** · [Созвездие охотника](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-13) · [Отзвук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-15) · [Стеклянный страж](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-19) · [Обратная волна](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-26) · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="vec-scale"></a>

#### Умножить вектор (`vec.scale`)

_Vector Scale_

Умножает вектор на число: 2 удлиняет вдвое, −1 разворачивает назад.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Вектор x y z: позиция или направление — смотря как его используют | 1 1 1 |  |
| множитель `scale` | Число | 1 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

**В гримуаре** · [Стеклянный страж](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-19) · [Небесная лестница](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-34) · [Попутный порыв](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-40) · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="vec-normalize"></a>

#### Нормализовать (`vec.normalize`)

_Normalize_

То же направление с длиной 1. Нулевой вектор остаётся нулевым.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Вектор x y z: позиция или направление — смотря как его используют | 0 1 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

**В гримуаре** · [Созвездие охотника](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-13) · [Отзвук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-15) · [Стеклянный страж](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-19) · [Обратная волна](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-26) · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44)

<a id="vec-dot"></a>

#### Скалярное произведение (`vec.dot`)

_Dot Product_

Скалярное произведение: больше нуля, если «a» и «b» смотрят в одну сторону, 0 при прямом угле, меньше нуля, если в разные.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |
| B `b` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Число |

**В гримуаре** · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44)

<a id="vec-cross"></a>

#### Векторное произведение (`vec.cross`)

_Cross Product_

Векторное произведение: вектор, перпендикулярный и «a», и «b». Удобно, чтобы найти направление вбок.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |
| B `b` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

**В гримуаре** · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43)

<a id="vec-lerp"></a>

#### Интерполяция векторов (`vec.lerp`)

_Vector Lerp_

Точка между «a» и «b»: при «t» = 0 это «a», при 1 — «b», при 0,5 — середина.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |
| B `b` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |
| t `t` | Число | 0.5 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

<a id="vec-reflect"></a>

#### Отразить (`vec.reflect`)

_Reflect_

Отражает направление от поверхности с заданной нормалью, как мяч от стены.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |
| нормаль → `normal` | → Направление: куда, x y z (а не где) | 0 1 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

<a id="vec-rotate"></a>

#### Повернуть вокруг оси (`vec.rotate`)

_Rotate Around Axis_

Поворачивает вектор вокруг оси на заданные градусы, против часовой стрелки, если ось смотрит на вас.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Вектор x y z: позиция или направление — смотря как его используют | 1 0 0 |  |
| ось → `axis` | → Направление: куда, x y z (а не где) | 0 1 0 |  |
| градусы `degrees` | Число | 90 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Вектор x y z: позиция или направление — смотря как его используют |

**В гримуаре** · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44)


### Измерить

<a id="vec-length"></a>

#### Длина вектора (`vec.length`)

_Vector Length_

Длина вектора; для расстояния — в блоках.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Число |

**В гримуаре** · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44)

<a id="vec-distance"></a>

#### Расстояние (`vec.distance`)

_Distance_

Расстояние между двумя точками в блоках.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| A `a` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |
| B `b` | Вектор x y z: позиция или направление — смотря как его используют | 0 0 0 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Число |

**В гримуаре** · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
