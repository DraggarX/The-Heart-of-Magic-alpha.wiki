# Блоки и мир

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Осмотреть

<a id="world-raycast"></a>

#### Луч (`world.raycast`)

_Raycast_

Находит, чего первым касается прямая. По умолчанию игнорирует заклинателя. До 128 блоков бесплатно, дальше всё дороже.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| откуда ◎ `origin` | ◎ Позиция: место в мире, x y z | глаза заклинателя |  |
| направление → `direction` | → Направление: куда, x y z (а не где) | куда смотрит заклинатель |  |
| расстояние `distance` | Число | 32 |  |
| бьёт сущности `hit_entities` _(под «ещё»)_ | Логическое | да |  |
| бьёт жидкости `hit_fluids` _(под «ещё»)_ | Логическое | нет |  |
| игнорировать `ignore` _(под «ещё»)_ | Сущность (без провода = заклинатель) | Заклинатель |  |

**Выходы:**

| Выход | Тип |
|---|---|
| попал `hit` | Логическое |
| где ◎ `position` | ◎ Позиция: место в мире, x y z |
| нормаль → `normal` | → Направление: куда, x y z (а не где) |
| позиция блока ◎ `block_pos` | ◎ Позиция: место в мире, x y z |
| цель `entity` | Сущность (без провода = заклинатель) |
| блок `block` | Блок |

**В гримуаре** · [Солнечный венец](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-07) · [Звездопад](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-08) · [Мальстрём](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-09) · [Небесный приговор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-10) · [Око бездны](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-11) · [Певец жил](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-28) · [Ткач туннелей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-29) · [Песнь лесоруба](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-32) · [Дорога фонарей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-33) · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="world-block-at"></a>

#### Блок в точке (`world.block_at`)

_Block At_

Блок в точке: сам блок, его ID, воздух ли он, твёрдый или жидкость, и насколько трудно его сломать.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |

**Выходы:**

| Выход | Тип |
|---|---|
| блок `block` | Блок |
| ID `id` | Текст |
| воздух `is_air` | Логическое |
| твёрдый `solid` | Логическое |
| жидкость `fluid` | Логическое |
| твёрдость `hardness` | Число |

<a id="world-block-tag"></a>

#### У блока есть тег (`world.block_tag`)

_Block Has Tag_

Истина, если у блока есть тег, например minecraft:logs.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| блок `block` | Блок | minecraft:stone | блок из списка |
| тег `tag` | Текст | minecraft:logs | тег блоков из списка |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Логическое |

<a id="world-surface"></a>

#### Высота поверхности (`world.surface`)

_Surface Height_

Высота земли под точкой без учёта листвы и сама точка, опущенная или поднятая на неё.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |

**Выходы:**

| Выход | Тип |
|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z |
| Y `y` | Число |

**В гримуаре** · [Дорога фонарей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-33)

<a id="world-info"></a>

#### Сведения о мире (`world.info`)

_World Info_

О мире в точке: игровое время, время суток (0–24000), дождь, гроза, день, свет, свет неба, биом и измерение.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |

**Выходы:**

| Выход | Тип |
|---|---|
| время `time` | Число |
| время суток `day_time` | Число |
| дождь `raining` | Логическое |
| гроза `thundering` | Логическое |
| день `is_day` | Логическое |
| свет `light` | Число |
| свет неба `sky_light` | Число |
| биом `biome` | Текст |
| измерение `dimension` | Текст |


### Изменить блоки

<a id="block-set"></a>

#### Поставить блок (`block.set`)

_Set Block_

Ставит блок в точку; если включено, только в воздух или заменяемое. Стоит маны по твёрдости блока; «поставлен» — получилось ли.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| блок `block` | Блок | minecraft:stone | блок из списка |
| только в пустое `only_replace_air` | Логическое | да |  |

**Выходы:**

| Выход | Тип |
|---|---|
| поставлен `placed` | Логическое |

**В гримуаре** · [Дорога фонарей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-33) · [Небесная лестница](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-34)

<a id="block-break"></a>

#### Сломать блок (`block.break`)

_Break Block_

Ломает блок в точке, если он не твёрже «макс. твёрдость»; по желанию с выпадением. Стоит маны по твёрдости.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| дроп `drop_items` | Логическое | да |  |
| макс. твёрдость `max_hardness` | Число | 50 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| сломан `broken` | Логическое |

<a id="block-fall"></a>

#### Обрушить блок (`block.fall`)

_Make Block Fall_

Превращает блок в падающую сущность. Бросить можно через «Задать скорость».

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |

**Выходы:**

| Выход | Тип |
|---|---|
| цель `entity` | Сущность (без провода = заклинатель) |

<a id="block-use-item"></a>

#### Применить предмет к блоку (`block.use_item`)

_Use Item On Block_

Применяет предмет как при клике заклинателя: мотыга, огниво, ведро, семена. Предмет — копия.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| сторона → `side` | → Направление: куда, x y z (а не где) | 0 1 0 |  |
| предмет `item` | Предмет | minecraft:flint_and_steel | предмет из списка |

Также здесь: [Вырастить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-nature#block-bonemeal) (Природа и яд), [Стихия и местность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-terrain) (Стихии: общее)


### Мир

Также здесь: [Задать погоду](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#world-weather) (Молния)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
