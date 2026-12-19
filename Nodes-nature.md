# Природа и яд

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Жизнь

<a id="block-bonemeal"></a>

#### Вырастить (`block.bonemeal`)

_Grow_

Заставляет растение в точке расти, как от костной муки. Платится, только если что-то выросло.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |

**Выходы:**

| Выход | Тип |
|---|---|
| выросло `grew` | Логическое |

**В гримуаре** · [Зелёный пульс](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-31)

<a id="nature-harvest"></a>

#### Сбор урожая (`nature.harvest`)

_Gather the Harvest_

Собирает каждый созревший урожай в радиусе без всякого инструмента и, если нужно, сразу сеет его снова из собранного. Подходит любой проводник; без мотыги стоит в полтора раза дороже «Жатвы».

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `center` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 3 |  |
| посадить снова `replant` | Логическое | да |  |

**Выходы:**

| Выход | Тип |
|---|---|
| кол-во `count` | Число |

<a id="item-consume"></a>

#### Забрать из инвентаря (`item.consume`)

_Consume From Inventory_

Реагенты: забирает предметы, только если их хватает.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `player` | Сущность (без провода = заклинатель) | Заклинатель |  |
| предмет `item` | Предмет | minecraft:arrow | предмет из списка |
| кол-во `count` | Число | 1 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| успех `success` | Логическое |

Также здесь: [Лечение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-heal) (Существа), [Насыщение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-food) (Существа)


### Звери

Также здесь: [Приручить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-tame) (Существа), [Посадить верхом](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-mount) (Существа), [Спешить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-dismount) (Существа), [Призвать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-summon) (Существа)

### Сильнейшие

<a id="nature-primal-root"></a>

#### Первобытный корень (`nature.primal_root`)

_Primal Root_

Появление сажает корень в первый твёрдый блок под точкой. Рост удлиняет тот же корень со скоростью в блоках в секунду и поворотом не быстрее 270°/с. Повторный сигнал роста меняет курс, пока корень растёт. Радиус и сила яда задаются при появлении. Корень раздвигает блоки, отравляет при касании и дополнительно бьёт движущимся остриём. Мана тратится по объёму прироста. После роста корень сереет и увядает максимум за минуту.

**Выполнение:** входы ▶ появление (`root_appear`), рост (`root_grow`); выходы ▶ корень появился (`root_ready`), далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `position` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 1.25 |  |
| сила яда `poison_strength` | Число | 1 |  |
| скорость, бл/с `speed` | Число | 6 |  |
| направление → `direction` | → Направление: куда, x y z (а не где) | куда смотрит заклинатель |  |
| поворот, °/с `turn_speed` | Число | 180 |  |
| время роста, с `growth_seconds` | Число | 3 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| корень `root` | Сущность (без провода = заклинатель) |
| острие корня `root_tip` | Вектор x y z: позиция или направление — смотря как его используют |


### Яд

Также здесь: [Есть метка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-has-mark) (Стихии: общее), [Наложить эффект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-effect) (Существа), [Прикрепить поведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#spell-behaviour) (Существа), [Есть поведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#spell-has-behaviour) (Существа), [Убрать поведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#spell-remove-behaviour) (Существа)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
