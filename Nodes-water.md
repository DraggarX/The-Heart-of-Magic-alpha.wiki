# Вода и лёд

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Вода

<a id="water-geyser"></a>

#### Гейзер (`water.geyser`)

_Geyser_

Вода бьёт из земли и высоко подбрасывает тех, кто там стоит.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 2 |  |
| высота `height` | Число | 8 |  |
| урон `amount` | Число | 3 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| попал `hit` | Список |

<a id="water-whirl"></a>

#### Водоворот (`water.whirl`)

_Whirlpool_

Вода крутится на месте и втягивает в середину всех, кто рядом, вымокших.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 6 |  |
| длительность, с `seconds` | Число | 5 |  |
| урон `amount` | Число | 1 |  |

**В гримуаре** · [Мальстрём](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-09)

<a id="water-drain"></a>

#### Осушить (`water.drain`)

_Draw Off_

Вся вода в шаре уходит.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `center` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 3 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| кол-во `count` | Число |

**В гримуаре** · [Сухая земля](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-39)

<a id="water-breath"></a>

#### Жабры (`water.breath`)

_Gills_

Дышит под водой и плавает как дельфин.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `target` | Сущность (без провода = заклинатель) | Заклинатель |  |
| длительность, с `seconds` | Число | 60 |  |

**В гримуаре** · [Идущий по волнам](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-36)

<a id="water-jet"></a>

#### Водяная струя (`water.jet`)

_Water Jet_

Узкая струя воды под огромным давлением: прорезает все блоки в пределах своей ширины на глубину своей силы. Песок, землю и гравий вымывает легко, камень медленно, а несокрушимое её останавливает. Вдоль разреза остаётся и растекается вода, земля по краям превращается в грязь, лава на пути застывает обсидианом. Задетых уносит вдоль струи и тушит. В жаре Незера струя превращается в пар: вдвое слабее и не оставляет воды.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| откуда ◎ `origin` | ◎ Позиция: место в мире, x y z | глаза заклинателя |  |
| направление → `direction` | → Направление: куда, x y z (а не где) | куда смотрит заклинатель |  |
| сила `power` | Число | 8 |  |
| ширина `width` | Число | 1.5 |  |

Также здесь: [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) (Стихии: общее)


### Лёд

<a id="water-ice-path"></a>

#### Ледяная тропа (`water.ice_path`)

_Ice Road_

Всё это время под ногами намерзает лёд, и над водой, и над пустотой, и тает за спиной.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `target` | Сущность (без провода = заклинатель) | Заклинатель |  |
| длительность, с `seconds` | Число | 10 |  |

Также здесь: [Наложить состояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#elem-state) (Огонь), [Усиление на время](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#elem-boost) (Огонь)


### Сильнейшие

<a id="water-glacier"></a>

#### Ледник (`water.glacier`)

_Glacier_

Разом падает холод: земля и вода на это время уходят под лёд, а все, кто там, замерзают и получают удар.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `center` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 8 |  |
| урон `amount` | Число | 8 |  |
| длительность, с `seconds` | Число | 20 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| кол-во `count` | Число |

**В гримуаре** · [Ледяной трон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-12)

<a id="water-deluge"></a>

#### Потоп (`water.deluge`)

_Deluge_

Вода падает как из прорванного неба: огонь гаснет, все мокрые, их сбивает с ног и бьёт каждую секунду. Следующие холод или молния падают на уже готовых.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `center` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 16 |  |
| урон `amount` | Число | 4 |  |
| длительность, с `seconds` | Число | 12 |  |


### Также изучается у воды

Также здесь: [Потушить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-extinguish) (Существа), [Снять эффект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-clear-effect) (Существа), [Починить предмет в руке](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-items#item-repair) (Предметы), [Торможение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-brake) (Силы и гравитация), [Сопротивление стихии](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-resist) (Стихии: общее)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
