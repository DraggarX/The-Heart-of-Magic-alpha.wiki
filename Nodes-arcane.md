# Чистая магия

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Области и ловушки

<a id="rune-scan"></a>

#### Почуять руны (`rune.scan`)

_Sense Runes_

Находит ждущие руны в радиусе и выдаёт только их позиции: ни чьи они, ни что в них. Исправленные руны больше не находятся. Ловушка может так понять, что с её соседями расправились. Чем шире, тем дороже.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `center` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 16 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| позиции `positions` | Список |
| кол-во `count` | Число |

Также здесь: [Создать область](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-area) (Снаряды, области, лучи), [При вторжении](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-trap) (Начало заклинания), [Триггер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#trigger-on) (Начало заклинания), [Снять триггеры](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#trigger-disarm) (Начало заклинания), [Ждущие триггеры](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#trigger-count) (Начало заклинания), [При разрушении руны](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-rune-broken) (Начало заклинания), [Руна рядом обезврежена](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-rune-defused) (Начало заклинания)


### Печати башен

<a id="event-tower-weather"></a>

#### Пока действует печать башни (`event.tower_weather`)

_While the Spire Seal Holds_

Подключённые визуальные слои создают погоду башни.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

<a id="tower-visual-field"></a>

#### Визуальный слой башни (`tower.visual_field`)

_Tower Weather Field_

Добавляет объёмный слой к печати башни.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| Field `field` | Текст | пусто |  |

<a id="tower-ward"></a>

#### Защита печати башни (`tower.ward`)

_Ward the Spire Seal_

Тратит ману сердца на сопротивление добыче, взрывам, мобам и заклинаниям изменения блоков. Печать всё ещё можно сломать.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| мана `mana` | Число | 16 |  |
| Slowdown `slowdown` | Число | 5 |  |

<a id="tower-collapse"></a>

#### Обрушить башню (`tower.collapse`)

_Collapse the Spire_

Предупреждение: если сломать печать вручную, пока внутри сердце, башня обрушится, а сердце погибнет.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)


### Зачаровать и защитить

<a id="item-enchant"></a>

#### Зачаровать предмет в руке (`item.enchant`)

_Enchant Held Item_

Накладывает зачарование заданного уровня на предмет в основной руке, в том числе выше обычного предела, до 255 — больше предмет удержать не может. Стоит маны по уровню, и по его квадрату.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `entity` | Сущность (без провода = заклинатель) | Заклинатель |  |
| чары `enchantment` | Текст | minecraft:sharpness | зачарование из списка |
| уровень `level` | Число | 1 |  |

Также здесь: [Создать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-create) (Стихии: общее), [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (Стихии: общее)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
