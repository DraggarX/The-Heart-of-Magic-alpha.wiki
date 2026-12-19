# Порядок действий

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Условия

<a id="flow-branch"></a>

#### Если (`flow.branch`)

_Branch_

Продолжает по «да» или «нет» в зависимости от условия.

**Выполнение:** вход ▶; выходы ▶ да (`true`), нет (`false`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| условие `condition` | Логическое | да |  |

**В гримуаре** · [Певец жил](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-28) · [Ткач туннелей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-29) · [Песнь лесоруба](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-32) · [Дорога фонарей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-33) · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="flow-chance"></a>

#### Шанс (`flow.chance`)

_Chance_

С вероятностью «процент» продолжает по «да», иначе по «нет».

**Выполнение:** вход ▶; выходы ▶ да (`yes`), нет (`no`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| процент `percent` | Число | 50 |  |

<a id="flow-switch"></a>

#### Выбор (`flow.switch`)

_Switch_

Продолжает по ветке «случай 0»…«случай 3» по значению, округлённому вниз; любое другое — по «иначе».

**Выполнение:** вход ▶; выходы ▶ случай 0 (`case0`), случай 1 (`case1`), случай 2 (`case2`), случай 3 (`case3`), иначе (`default`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| значение `value` | Число | 0 |  |


### Повторы

<a id="flow-repeat"></a>

#### Повторить (`flow.repeat`)

_Repeat_

Выполняет «тело» «кол-во» раз, «индекс» идёт 0, 1, 2…, затем продолжает по «конец».

**Выполнение:** вход ▶; выходы ▶ тело (`body`), конец (`done`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| кол-во `count` | Число | 5 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| индекс `index` | Число |

**В гримуаре** · [Звездопад](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-08) · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="flow-foreach"></a>

#### Для каждого (`flow.foreach`)

_For Each_

Выполняет «тело» для каждого элемента списка, с самим элементом и его индексом, затем продолжает по «конец».

**Выполнение:** вход ▶; выходы ▶ тело (`body`), конец (`done`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| список `list` | Список | Ничего: его нужно подключить |  |

**Выходы:**

| Выход | Тип |
|---|---|
| элемент `element` | Любое значение |
| индекс `index` | Число |

**В гримуаре** · [Звёздный выстрел](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-02) · [Ледяные иглы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-04) · [Созвездие охотника](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-13) · [Отзвук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-15) · [Поле суда](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-17) · [Поле стража](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-22) · [Звёздное убежище](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-23) · [Зелёный пульс](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-31) · [Дорога фонарей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-33) · [Небесная лестница](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-34) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="flow-while"></a>

#### Пока (`flow.while`)

_While_

Длинные циклы продолжатся на следующем тике и расходуют ману.

**Выполнение:** вход ▶; выходы ▶ тело (`body`), конец (`done`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| условие `condition` | Логическое | нет |  |

<a id="flow-sequence"></a>

#### Последовательность (`flow.sequence`)

_Sequence_

Запускает выходы по очереди, каждый до конца.

**Выполнение:** вход ▶; выходы ▶ Then1 (`then1`), Then2 (`then2`), Then3 (`then3`), Then4 (`then4`), Then5 (`then5`), Then6 (`then6`)

**В гримуаре** · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)


### Время

<a id="flow-every"></a>

#### Раз в (`flow.every`)

_Once Every_

Пропускает действие не чаще одного раза в столько секунд, в первый раз сразу. Удерживаемое заклинание срабатывает каждый тик, а так, например, раз в секунду. У каждого снаряда и области свой отсчёт.

**Выполнение:** вход ▶; выходы ▶ далее (`then`), Otherwise (`otherwise`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| интервал, с `seconds` | Число | 1 |  |

<a id="flow-wait"></a>

#### Подождать (`flow.wait`)

_Wait_

Ждёт «тики» (20 в секунду), затем продолжает. Остальное заклинание тем временем работает.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| ждать, с `ticks` | Число | 1 |  |

**В гримуаре** · [Звездопад](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-08) · [Небесный приговор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-10) · [Созвездие охотника](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-13) · [Небесная лестница](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-34) · [Хранитель очага](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-35) · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="flow-cooldown"></a>

#### Перезарядка жезла (`flow.cooldown`)

_Set Wand Cooldown_

Ставит предмет в основной руке заклинателя на перезарядку на «тики» (20 в секунду).

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| перезарядка, с `ticks` | Число | 1 |  |


### Функции и потоки

<a id="event-custom"></a>

#### Функция (`event.custom`)

_Function_

Именованная часть заклинания, запускается узлом «Вызвать функцию». Может вызывать саму себя.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| имя `name` | Текст | my_function |  |

**Выходы:**

| Выход | Тип |
|---|---|
| A `a` | Любое значение |
| B `b` | Любое значение |
| C `c` | Любое значение |
| D `d` | Любое значение |

**В гримуаре** · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="flow-call"></a>

#### Вызвать функцию (`flow.call`)

_Call Function_

Запускает «Функцию» с этим именем, передаёт ей a…d и выдаёт то, что вернул её «Вернуть».

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| имя `name` | Текст | my_function |  |
| A `a` | Любое значение | ничего |  |
| B `b` | Любое значение | ничего |  |
| C `c` | Любое значение | ничего |  |
| D `d` | Любое значение | ничего |  |

**Выходы:**

| Выход | Тип |
|---|---|
| результат `result` | Любое значение |

**В гримуаре** · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="flow-return"></a>

#### Вернуть (`flow.return`)

_Return_

Завершает текущую функцию и отдаёт «значение» вызвавшему её «Вызвать функцию».

**Выполнение:** вход ▶

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| значение `value` | Любое значение | ничего |  |

**В гримуаре** · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="flow-start"></a>

#### Запустить функцию (`flow.start`)

_Start Function_

Как «Вызвать функцию», но отдельным потоком: не ждёт завершения.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| имя `name` | Текст | my_function |  |
| A `a` | Любое значение | ничего |  |
| B `b` | Любое значение | ничего |  |
| C `c` | Любое значение | ничего |  |
| D `d` | Любое значение | ничего |  |

<a id="flow-fork"></a>

#### Разветвить (`flow.fork`)

_Fork_

Запускает «parallel» отдельным потоком и идёт дальше.

**Выполнение:** вход ▶; выходы ▶ далее (`then`), параллельно (`parallel`)


### Остановка

<a id="flow-stop"></a>

#### Остановить поток (`flow.stop`)

_Stop Thread_

Останавливает здесь этот поток заклинания. Другие потоки (ожидания, триггеры, снаряды) продолжают работу.

**Выполнение:** вход ▶

<a id="flow-stop-all"></a>

#### Остановить заклинание (`flow.stop_all`)

_Stop Spell_

Останавливает все потоки, снаряды и поведения этого каста.

**Выполнение:** вход ▶

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
