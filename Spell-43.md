# Маятник возмездия

Фиксирует противника на десять секунд. Близкий рывок тормозится и сбивается вбок перед ответным выстрелом. Опасные обычные снаряды отводятся по одному разу. Всего четыре перехвата или контратаки, пауза — секунда; сквозь стены не стреляет.

*Pendulum Of Reprisal* · 140 нод · 188 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Комментарий](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-misc#misc-comment) (`misc.comment`) | `text` = `REACTION / Сближение проверяется по скалярному произведению. Снаряды учитываются по траектории; память исключает повторный перехват.` |
| 2 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `distance` = `32` |
| 3 | [Здоровье сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-vitals) (`ent.vitals`) | — |
| 4 | [Ближайшая сущность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-nearest) (`ent.nearest`) | `radius` = `24`, `filter` = `enemies_of_caster` |
| 5 | [Выбрать значение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-select) (`logic.select`) | — |
| 6 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 7 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `target` |
| 8 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `4.0` |
| 9 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `charges` |
| 10 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.0` |
| 11 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `recovery` |
| 12 | [Создать список](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-make) (`list.make`) | — |
| 13 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `handled` |
| 14 | [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) (`flow.call`) | `name` = `pendulum` |
| 15 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `target` |
| 16 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 17 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 18 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 19 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 20 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `40.0` |
| 21 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.le` |
| 22 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 23 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `charges` |
| 24 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 25 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 26 | [Функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#event-custom) (`event.custom`) | `name` = `pendulum` |
| 27 | [Повторить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-repeat) (`flow.repeat`) | `count` = `50` |
| 28 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 29 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 30 | [Вернуть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-return) (`flow.return`) | — |
| 31 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.2` |
| 32 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 33 | [Прибавить к переменной](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-add) (`var.add`) | `name` = `recovery`, `amount` = `-1` |
| 34 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `recovery` |
| 35 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.le` |
| 36 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 37 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 38 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 39 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 40 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 41 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 42 | [Скалярное произведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-dot) (`vec.dot`) | — |
| 43 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.08` |
| 44 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 45 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 46 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 47 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `5.0` |
| 48 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 49 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 50 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 51 | [Вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-vector) (`data.vector`) | `value` = `0 1 0` |
| 52 | [Векторное произведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-cross) (`vec.cross`) | — |
| 53 | [Вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-vector) (`data.vector`) | `value` = `1 0 0` |
| 54 | [Длина вектора](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-length) (`vec.length`) | — |
| 55 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.001` |
| 56 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 57 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 58 | [Выбрать значение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-select) (`logic.select`) | — |
| 59 | [Торможение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-brake) (`force.brake`) | `keep` = `0.25` |
| 60 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.65` |
| 61 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 62 | [Скорость](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#ent-velocity) (`ent.velocity`) | `mode` = `ent.add_velocity` |
| 63 | [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) (`flow.call`) | `name` = `counter` |
| 64 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 65 | [Сущности в радиусе](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-in-radius) (`ent.in_radius`) | `radius` = `12`, `filter` = `projectiles` |
| 66 | [Список содержит](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-contains) (`list.contains`) | — |
| 67 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `handled` |
| 68 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 69 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 70 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 71 | [Скалярное произведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-dot) (`vec.dot`) | — |
| 72 | [Скалярное произведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-dot) (`vec.dot`) | — |
| 73 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `-1.0` |
| 74 | [Умножить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-mul) (`math.mul`) | — |
| 75 | [Максимум](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-max) (`math.max`) | — |
| 76 | [Разделить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-div) (`math.div`) | — |
| 77 | [Длина вектора](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-length) (`vec.length`) | — |
| 78 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 79 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 80 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `-0.01` |
| 81 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 82 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `30.0` |
| 83 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.le` |
| 84 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `2.5` |
| 85 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 86 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 87 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 88 | [Не](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-not) (`logic.not`) | — |
| 89 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 90 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.le` |
| 91 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 92 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 93 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 94 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 95 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 96 | [Векторное произведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-cross) (`vec.cross`) | — |
| 97 | [Длина вектора](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-length) (`vec.length`) | — |
| 98 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 99 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 100 | [Выбрать значение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-select) (`logic.select`) | — |
| 101 | [Добавить в список](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-append) (`list.append`) | — |
| 102 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `handled` |
| 103 | [Торможение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-brake) (`force.brake`) | `keep` = `0.2` |
| 104 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.9` |
| 105 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 106 | [Скорость](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#ent-velocity) (`ent.velocity`) | `mode` = `ent.add_velocity` |
| 107 | [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) (`flow.call`) | `name` = `counter` |
| 108 | [Функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#event-custom) (`event.custom`) | `name` = `counter` |
| 109 | [Прибавить к переменной](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-add) (`var.add`) | `name` = `charges`, `amount` = `-1` |
| 110 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `recovery` |
| 111 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.15` |
| 112 | [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) (`flow.call`) | `name` = `answer` |
| 113 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 114 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 115 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `2.0` |
| 116 | [Разделить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-div) (`math.div`) | — |
| 117 | [Ограничить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-clamp) (`math.clamp`) | `min` = `0`, `max` = `20` |
| 118 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 119 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 120 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 121 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 122 | [Функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#event-custom) (`event.custom`) | `name` = `answer` |
| 123 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 124 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 125 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 126 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.le` |
| 127 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 128 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `hit_entities` = `false` |
| 129 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 130 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 131 | [Не](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-not) (`logic.not`) | — |
| 132 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 133 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 134 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `7.0` |
| 135 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 136 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `2.0`, `lifetime` = `2.5`, `size` = `0.55`, `shape` = `star`, `color` = `#B7D8FF`, `trail` = `thom:glow` |
| 137 | [Напитать стихией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#elem-imbue) (`elem.imbue`) | `element` = `lightning` |
| 138 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 139 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 140 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#B7D8FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 6 · `then` | 7 · `exec` |
| 7 · `then` | 9 · `exec` |
| 9 · `then` | 11 · `exec` |
| 11 · `then` | 13 · `exec` |
| 13 · `then` | 14 · `exec` |
| 26 · `then` | 27 · `exec` |
| 27 · `body` | 28 · `exec` |
| 28 · `then1` | 29 · `exec` |
| 29 · `false` | 30 · `exec` |
| 28 · `then2` | 31 · `exec` |
| 29 · `true` | 32 · `exec` |
| 32 · `then1` | 33 · `exec` |
| 32 · `then2` | 36 · `exec` |
| 36 · `true` | 37 · `exec` |
| 37 · `then1` | 50 · `exec` |
| 50 · `true` | 59 · `exec` |
| 59 · `then` | 62 · `exec` |
| 62 · `then` | 63 · `exec` |
| 37 · `then2` | 64 · `exec` |
| 64 · `body` | 94 · `exec` |
| 94 · `true` | 102 · `exec` |
| 102 · `then` | 103 · `exec` |
| 103 · `then` | 106 · `exec` |
| 106 · `then` | 107 · `exec` |
| 108 · `then` | 109 · `exec` |
| 109 · `then` | 110 · `exec` |
| 110 · `then` | 111 · `exec` |
| 111 · `then` | 112 · `exec` |
| 122 · `then` | 133 · `exec` |
| 136 · `then` | 137 · `exec` |
| 133 · `true` | 136 · `exec` |
| 139 · `then` | 140 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 2 · `entity` | 3 · `entity` |
| 3 · `is_living` | 5 · `condition` |
| 2 · `entity` | 5 · `if_true` |
| 4 · `entity` | 5 · `if_false` |
| 5 · `result` | 7 · `value` |
| 8 · `out` | 9 · `value` |
| 10 · `out` | 11 · `value` |
| 12 · `list` | 13 · `value` |
| 15 · `value` | 16 · `entity` |
| 15 · `value` | 17 · `entity` |
| 17 · `center` | 19 · `a` |
| 18 · `center` | 19 · `b` |
| 19 · `result` | 21 · `a` |
| 20 · `out` | 21 · `b` |
| 16 · `alive` | 22 · `a` |
| 21 · `result` | 22 · `b` |
| 23 · `value` | 24 · `a` |
| 10 · `out` | 24 · `b` |
| 22 · `result` | 25 · `a` |
| 24 · `result` | 25 · `b` |
| 25 · `result` | 29 · `condition` |
| 34 · `value` | 35 · `a` |
| 10 · `out` | 35 · `b` |
| 35 · `result` | 36 · `condition` |
| 15 · `value` | 38 · `entity` |
| 18 · `center` | 39 · `a` |
| 38 · `center` | 39 · `b` |
| 39 · `result` | 40 · `a` |
| 15 · `value` | 41 · `entity` |
| 41 · `velocity` | 42 · `a` |
| 40 · `result` | 42 · `b` |
| 42 · `result` | 44 · `a` |
| 43 · `out` | 44 · `b` |
| 15 · `value` | 45 · `entity` |
| 18 · `center` | 46 · `a` |
| 45 · `center` | 46 · `b` |
| 46 · `result` | 48 · `a` |
| 47 · `out` | 48 · `b` |
| 44 · `result` | 49 · `a` |
| 48 · `result` | 49 · `b` |
| 49 · `result` | 50 · `condition` |
| 40 · `result` | 52 · `a` |
| 51 · `out` | 52 · `b` |
| 52 · `result` | 54 · `a` |
| 54 · `result` | 56 · `a` |
| 55 · `out` | 56 · `b` |
| 52 · `result` | 57 · `a` |
| 56 · `result` | 58 · `condition` |
| 57 · `result` | 58 · `if_true` |
| 53 · `out` | 58 · `if_false` |
| 15 · `value` | 59 · `target` |
| 58 · `result` | 61 · `a` |
| 60 · `out` | 61 · `scale` |
| 15 · `value` | 62 · `target` |
| 61 · `result` | 62 · `velocity` |
| 65 · `entities` | 64 · `list` |
| 67 · `value` | 66 · `list` |
| 64 · `element` | 66 · `element` |
| 64 · `element` | 68 · `entity` |
| 68 · `center` | 69 · `a` |
| 18 · `center` | 69 · `b` |
| 64 · `element` | 70 · `entity` |
| 69 · `result` | 71 · `a` |
| 70 · `velocity` | 71 · `b` |
| 70 · `velocity` | 72 · `a` |
| 70 · `velocity` | 72 · `b` |
| 71 · `result` | 74 · `a` |
| 73 · `out` | 74 · `b` |
| 72 · `result` | 75 · `a` |
| 55 · `out` | 75 · `b` |
| 74 · `result` | 76 · `a` |
| 75 · `result` | 76 · `b` |
| 70 · `velocity` | 78 · `a` |
| 76 · `result` | 78 · `scale` |
| 69 · `result` | 79 · `a` |
| 78 · `result` | 79 · `b` |
| 79 · `result` | 77 · `a` |
| 71 · `result` | 81 · `a` |
| 80 · `out` | 81 · `b` |
| 76 · `result` | 83 · `a` |
| 82 · `out` | 83 · `b` |
| 77 · `result` | 85 · `a` |
| 84 · `out` | 85 · `b` |
| 83 · `result` | 86 · `a` |
| 85 · `result` | 86 · `b` |
| 81 · `result` | 87 · `a` |
| 86 · `result` | 87 · `b` |
| 66 · `result` | 88 · `a` |
| 87 · `result` | 89 · `a` |
| 88 · `result` | 89 · `b` |
| 34 · `value` | 90 · `a` |
| 10 · `out` | 90 · `b` |
| 23 · `value` | 91 · `a` |
| 10 · `out` | 91 · `b` |
| 90 · `result` | 92 · `a` |
| 91 · `result` | 92 · `b` |
| 89 · `result` | 93 · `a` |
| 92 · `result` | 93 · `b` |
| 93 · `result` | 94 · `condition` |
| 64 · `element` | 95 · `entity` |
| 95 · `velocity` | 96 · `a` |
| 51 · `out` | 96 · `b` |
| 96 · `result` | 97 · `a` |
| 97 · `result` | 98 · `a` |
| 55 · `out` | 98 · `b` |
| 96 · `result` | 99 · `a` |
| 98 · `result` | 100 · `condition` |
| 99 · `result` | 100 · `if_true` |
| 53 · `out` | 100 · `if_false` |
| 67 · `value` | 101 · `list` |
| 64 · `element` | 101 · `element` |
| 101 · `list` | 102 · `value` |
| 64 · `element` | 103 · `target` |
| 100 · `result` | 105 · `a` |
| 104 · `out` | 105 · `scale` |
| 64 · `element` | 106 · `target` |
| 105 · `result` | 106 · `velocity` |
| 47 · `out` | 110 · `value` |
| 15 · `value` | 113 · `entity` |
| 18 · `eyes` | 114 · `a` |
| 113 · `center` | 114 · `b` |
| 114 · `result` | 116 · `a` |
| 115 · `out` | 116 · `b` |
| 116 · `result` | 117 · `value` |
| 15 · `value` | 118 · `entity` |
| 15 · `value` | 119 · `entity` |
| 119 · `velocity` | 120 · `a` |
| 117 · `result` | 120 · `scale` |
| 118 · `center` | 121 · `a` |
| 120 · `result` | 121 · `b` |
| 15 · `value` | 123 · `entity` |
| 15 · `value` | 124 · `entity` |
| 124 · `center` | 125 · `a` |
| 18 · `center` | 125 · `b` |
| 125 · `result` | 126 · `a` |
| 20 · `out` | 126 · `b` |
| 123 · `alive` | 127 · `a` |
| 126 · `result` | 127 · `b` |
| 18 · `eyes` | 128 · `origin` |
| 121 · `result` | 129 · `a` |
| 18 · `eyes` | 129 · `b` |
| 129 · `result` | 128 · `direction` |
| 18 · `eyes` | 130 · `a` |
| 121 · `result` | 130 · `b` |
| 130 · `result` | 128 · `distance` |
| 128 · `hit` | 131 · `a` |
| 127 · `result` | 132 · `a` |
| 131 · `result` | 132 · `b` |
| 132 · `result` | 133 · `condition` |
| 121 · `result` | 135 · `a` |
| 18 · `eyes` | 135 · `b` |
| 18 · `eyes` | 136 · `origin` |
| 135 · `result` | 136 · `direction` |
| 134 · `out` | 137 · `amount` |
| 136 · `projectile` | 137 · `entity` |
| 138 · `position` | 140 · `position` |

[← Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Бастион переменного фронта →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
