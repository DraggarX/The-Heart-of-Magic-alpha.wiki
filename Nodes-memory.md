# Память

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### На один каст

<a id="var-set"></a>

#### Задать переменную (`var.set`)

_Set Variable_

Переменные живут один каст и общие для его снарядов.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| имя `name` | Текст | x |  |
| значение `value` | Любое значение | Ничего: его нужно подключить |  |

**В гримуаре** · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="var-get"></a>

#### Получить переменную (`var.get`)

_Get Variable_

Читает переменную этого каста по имени. Ничего, если её не задавали.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| имя `name` | Текст | x |  |

**Выходы:**

| Выход | Тип |
|---|---|
| значение `value` | Любое значение |

**В гримуаре** · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="var-add"></a>

#### Прибавить к переменной (`var.add`)

_Add To Variable_

Прибавляет «сколько» к числовой переменной (незаданная считается нулём) и выдаёт новое значение.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| имя `name` | Текст | x |  |
| прибавить `amount` | Число | 1 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| значение `value` | Число |

**В гримуаре** · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)


### На существе

<a id="mem-set"></a>

#### Запомнить (`mem.set`)

_Remember_

Хранит значение на сущности до перезапуска сервера. Работает между кастами.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `entity` | Сущность (без провода = заклинатель) | Заклинатель |  |
| ключ `key` | Текст | mark |  |
| значение `value` | Любое значение | Ничего: его нужно подключить |  |

<a id="mem-get"></a>

#### Вспомнить (`mem.get`)

_Recall_

Вспоминает, что «Запомнить» сохранило на сущности под «ключом»; «есть» — было ли что-то.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `entity` | Сущность (без провода = заклинатель) | Заклинатель |  |
| ключ `key` | Текст | mark |  |

**Выходы:**

| Выход | Тип |
|---|---|
| значение `value` | Любое значение |
| есть `exists` | Логическое |

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
