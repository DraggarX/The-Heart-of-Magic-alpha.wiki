# Порядок на схеме

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Порядок на схеме

<a id="misc-comment"></a>

#### Комментарий (`misc.comment`)

_Comment_

Заметка на холсте. В заклинании ничего не делает.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| текст `text` | Текст | ... |  |

**В гримуаре** · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="misc-reroute"></a>

#### Перевалка (`misc.reroute`)

_Reroute_

Пропускает значение как есть; помогает упорядочить длинные провода.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| вход `in` | Любое значение | Ничего: его нужно подключить |  |

**Выходы:**

| Выход | Тип |
|---|---|
| выход `out` | Любое значение |

<a id="misc-print"></a>

#### Отладка (`misc.print`)

_Debug Print_

Пишет любое значение в чат заклинателю, а в 3D-показе — слева снизу. Чтобы узнать, что на самом деле лежит в заклинании.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| значение `value` | Любое значение | Ничего: его нужно подключить |  |
| Label `label` | Текст | пусто |  |

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
