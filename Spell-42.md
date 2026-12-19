# Расколотая дуэль

Фиксирует существо и отсекает до двух врагов рядом с ним. Боковые стены сохраняют линию огня, задняя мешает отступить, пространственная печать запрещает телепортацию. При сближении цель отталкивает. До десяти секунд; гибель или уход цели завершают дуэль.

*Fractured Duel* · 124 нод · 184 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Комментарий](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-misc#misc-comment) (`misc.comment`) | `text` = `GEOMETRY / Боковые перегородки стоят вне линии выстрела. Два сопровождающих выбираются один раз; движение цели пересчитывается.` |
| 2 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `distance` = `32` |
| 3 | [Здоровье сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-vitals) (`ent.vitals`) | — |
| 4 | [Ближайшая сущность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-nearest) (`ent.nearest`) | `radius` = `24`, `filter` = `enemies_of_caster` |
| 5 | [Выбрать значение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-select) (`logic.select`) | — |
| 6 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 7 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `target` |
| 8 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `target` |
| 9 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 10 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 11 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 12 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 13 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `40.0` |
| 14 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.le` |
| 15 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 16 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 17 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 18 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 19 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 20 | [Разобрать вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-break) (`vec.break`) | — |
| 21 | [Создать вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-make) (`vec.make`) | — |
| 22 | [Вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-vector) (`data.vector`) | `value` = `0 0 1` |
| 23 | [Длина вектора](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-length) (`vec.length`) | — |
| 24 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.001` |
| 25 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 26 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 27 | [Выбрать значение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-select) (`logic.select`) | — |
| 28 | [Вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-vector) (`data.vector`) | `value` = `0 1 0` |
| 29 | [Векторное произведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-cross) (`vec.cross`) | — |
| 30 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 31 | [Сущности в радиусе](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-in-radius) (`ent.in_radius`) | `radius` = `10`, `filter` = `enemies_of_caster` |
| 32 | [Убрать из списка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-remove) (`list.remove`) | — |
| 33 | [Сортировать по расстоянию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-sort-distance) (`list.sort_distance`) | — |
| 34 | [Часть списка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-slice) (`list.slice`) | `count` = `2` |
| 35 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `escorts` |
| 36 | [Пространственный барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-space) (`barrier.space`) | `radius` = `6`, `durability` = `36`, `use_follow` = `true` |
| 37 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `seal` |
| 38 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `2.8` |
| 39 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 40 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 41 | [Создать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-create) (`barrier.create`) | `shape` = `polygon`, `corners` = `4`, `radius` = `2.7`, `durability` = `28.0`, `physical` = `true` |
| 42 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `left` |
| 43 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `-2.8` |
| 44 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 45 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 46 | [Создать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-create) (`barrier.create`) | `shape` = `polygon`, `corners` = `4`, `radius` = `2.7`, `durability` = `28.0`, `physical` = `true` |
| 47 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `right` |
| 48 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `3.0` |
| 49 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 50 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 51 | [Создать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-create) (`barrier.create`) | `shape` = `polygon`, `corners` = `4`, `radius` = `2.7`, `durability` = `28.0`, `physical` = `true` |
| 52 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `rear` |
| 53 | [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) (`flow.call`) | `name` = `duel` |
| 54 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 55 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `left` |
| 56 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 57 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `right` |
| 58 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 59 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `rear` |
| 60 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 61 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `seal` |
| 62 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 63 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `10.5` |
| 64 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 65 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 66 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 67 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 68 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 69 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 70 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 71 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.le` |
| 72 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 73 | [Функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#event-custom) (`event.custom`) | `name` = `duel` |
| 74 | [Повторить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-repeat) (`flow.repeat`) | `count` = `20` |
| 75 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 76 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 77 | [Вернуть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-return) (`flow.return`) | — |
| 78 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.5` |
| 79 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 80 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 81 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 82 | [Переместить барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-move) (`barrier.move`) | `seconds` = `0.2` |
| 83 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 84 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 85 | [Переместить барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-move) (`barrier.move`) | `seconds` = `0.2` |
| 86 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 87 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 88 | [Переместить барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-move) (`barrier.move`) | `seconds` = `0.2` |
| 89 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 90 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `escorts` |
| 91 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 92 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 93 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `5.0` |
| 94 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 95 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 96 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 97 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 98 | [Отбросить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#ent-knockback) (`ent.knockback`) | `strength` = `0.55` |
| 99 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 100 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `3.5` |
| 101 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 102 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 103 | [Отбросить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#ent-knockback) (`ent.knockback`) | `strength` = `0.65` |
| 104 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 105 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 106 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `1.7` |
| 107 | [Разделить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-div) (`math.div`) | — |
| 108 | [Ограничить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-clamp) (`math.clamp`) | `min` = `0`, `max` = `20` |
| 109 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 110 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 111 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 112 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 113 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `hit_entities` = `false` |
| 114 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 115 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 116 | [Не](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-not) (`logic.not`) | — |
| 117 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 118 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `4.0` |
| 119 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 120 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `1.7`, `lifetime` = `2.5`, `size` = `0.55`, `shape` = `star`, `color` = `#B7D8FF`, `trail` = `thom:glow` |
| 121 | [Напитать стихией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#elem-imbue) (`elem.imbue`) | `element` = `arcane` |
| 122 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 123 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 124 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#B7D8FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 6 · `then` | 7 · `exec` |
| 7 · `then` | 16 · `exec` |
| 16 · `true` | 17 · `exec` |
| 17 · `then1` | 35 · `exec` |
| 17 · `then2` | 36 · `exec` |
| 36 · `then` | 37 · `exec` |
| 17 · `then3` | 41 · `exec` |
| 41 · `then` | 42 · `exec` |
| 42 · `then` | 46 · `exec` |
| 46 · `then` | 47 · `exec` |
| 47 · `then` | 51 · `exec` |
| 51 · `then` | 52 · `exec` |
| 17 · `then4` | 53 · `exec` |
| 17 · `then5` | 54 · `exec` |
| 54 · `then` | 56 · `exec` |
| 56 · `then` | 58 · `exec` |
| 58 · `then` | 60 · `exec` |
| 62 · `then` | 63 · `exec` |
| 63 · `then` | 64 · `exec` |
| 64 · `then` | 65 · `exec` |
| 65 · `then` | 66 · `exec` |
| 66 · `then` | 67 · `exec` |
| 73 · `then` | 74 · `exec` |
| 74 · `body` | 75 · `exec` |
| 75 · `then1` | 76 · `exec` |
| 76 · `false` | 77 · `exec` |
| 75 · `then2` | 78 · `exec` |
| 76 · `true` | 79 · `exec` |
| 79 · `then1` | 82 · `exec` |
| 82 · `then` | 85 · `exec` |
| 85 · `then` | 88 · `exec` |
| 79 · `then2` | 89 · `exec` |
| 89 · `body` | 97 · `exec` |
| 97 · `true` | 98 · `exec` |
| 79 · `then3` | 102 · `exec` |
| 102 · `true` | 103 · `exec` |
| 79 · `then4` | 117 · `exec` |
| 120 · `then` | 121 · `exec` |
| 117 · `true` | 120 · `exec` |
| 123 · `then` | 124 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 2 · `entity` | 3 · `entity` |
| 3 · `is_living` | 5 · `condition` |
| 2 · `entity` | 5 · `if_true` |
| 4 · `entity` | 5 · `if_false` |
| 5 · `result` | 7 · `value` |
| 8 · `value` | 9 · `entity` |
| 8 · `value` | 10 · `entity` |
| 10 · `center` | 12 · `a` |
| 11 · `center` | 12 · `b` |
| 12 · `result` | 14 · `a` |
| 13 · `out` | 14 · `b` |
| 9 · `alive` | 15 · `a` |
| 14 · `result` | 15 · `b` |
| 15 · `result` | 16 · `condition` |
| 8 · `value` | 18 · `entity` |
| 18 · `center` | 19 · `a` |
| 11 · `center` | 19 · `b` |
| 19 · `result` | 20 · `vector` |
| 20 · `x` | 21 · `x` |
| 20 · `z` | 21 · `z` |
| 21 · `vector` | 23 · `a` |
| 23 · `result` | 25 · `a` |
| 24 · `out` | 25 · `b` |
| 21 · `vector` | 26 · `a` |
| 25 · `result` | 27 · `condition` |
| 26 · `result` | 27 · `if_true` |
| 22 · `out` | 27 · `if_false` |
| 27 · `result` | 29 · `a` |
| 28 · `out` | 29 · `b` |
| 29 · `result` | 30 · `a` |
| 18 · `center` | 31 · `center` |
| 31 · `entities` | 32 · `list` |
| 8 · `value` | 32 · `element` |
| 32 · `list` | 33 · `list` |
| 18 · `center` | 33 · `from` |
| 33 · `list` | 34 · `list` |
| 34 · `list` | 35 · `value` |
| 8 · `value` | 36 · `follow` |
| 36 · `barrier` | 37 · `value` |
| 30 · `result` | 39 · `a` |
| 38 · `out` | 39 · `scale` |
| 18 · `center` | 40 · `a` |
| 39 · `result` | 40 · `b` |
| 40 · `result` | 41 · `center` |
| 30 · `result` | 41 · `normal` |
| 41 · `barrier` | 42 · `value` |
| 30 · `result` | 44 · `a` |
| 43 · `out` | 44 · `scale` |
| 18 · `center` | 45 · `a` |
| 44 · `result` | 45 · `b` |
| 45 · `result` | 46 · `center` |
| 30 · `result` | 46 · `normal` |
| 46 · `barrier` | 47 · `value` |
| 27 · `result` | 49 · `a` |
| 48 · `out` | 49 · `scale` |
| 18 · `center` | 50 · `a` |
| 49 · `result` | 50 · `b` |
| 50 · `result` | 51 · `center` |
| 27 · `result` | 51 · `normal` |
| 51 · `barrier` | 52 · `value` |
| 55 · `value` | 54 · `barrier` |
| 57 · `value` | 56 · `barrier` |
| 59 · `value` | 58 · `barrier` |
| 61 · `value` | 60 · `barrier` |
| 55 · `value` | 64 · `barrier` |
| 57 · `value` | 65 · `barrier` |
| 59 · `value` | 66 · `barrier` |
| 61 · `value` | 67 · `barrier` |
| 8 · `value` | 68 · `entity` |
| 8 · `value` | 69 · `entity` |
| 69 · `center` | 70 · `a` |
| 11 · `center` | 70 · `b` |
| 70 · `result` | 71 · `a` |
| 13 · `out` | 71 · `b` |
| 68 · `alive` | 72 · `a` |
| 71 · `result` | 72 · `b` |
| 72 · `result` | 76 · `condition` |
| 30 · `result` | 80 · `a` |
| 38 · `out` | 80 · `scale` |
| 18 · `center` | 81 · `a` |
| 80 · `result` | 81 · `b` |
| 55 · `value` | 82 · `barrier` |
| 81 · `result` | 82 · `position` |
| 30 · `result` | 82 · `normal` |
| 30 · `result` | 83 · `a` |
| 43 · `out` | 83 · `scale` |
| 18 · `center` | 84 · `a` |
| 83 · `result` | 84 · `b` |
| 57 · `value` | 85 · `barrier` |
| 84 · `result` | 85 · `position` |
| 30 · `result` | 85 · `normal` |
| 27 · `result` | 86 · `a` |
| 48 · `out` | 86 · `scale` |
| 18 · `center` | 87 · `a` |
| 86 · `result` | 87 · `b` |
| 59 · `value` | 88 · `barrier` |
| 87 · `result` | 88 · `position` |
| 27 · `result` | 88 · `normal` |
| 90 · `value` | 89 · `list` |
| 89 · `element` | 91 · `entity` |
| 91 · `center` | 92 · `a` |
| 18 · `center` | 92 · `b` |
| 92 · `result` | 94 · `a` |
| 93 · `out` | 94 · `b` |
| 89 · `element` | 95 · `entity` |
| 95 · `alive` | 96 · `a` |
| 94 · `result` | 96 · `b` |
| 96 · `result` | 97 · `condition` |
| 89 · `element` | 98 · `target` |
| 18 · `center` | 98 · `from` |
| 18 · `center` | 99 · `a` |
| 11 · `center` | 99 · `b` |
| 99 · `result` | 101 · `a` |
| 100 · `out` | 101 · `b` |
| 101 · `result` | 102 · `condition` |
| 8 · `value` | 103 · `target` |
| 8 · `value` | 104 · `entity` |
| 11 · `eyes` | 105 · `a` |
| 104 · `center` | 105 · `b` |
| 105 · `result` | 107 · `a` |
| 106 · `out` | 107 · `b` |
| 107 · `result` | 108 · `value` |
| 8 · `value` | 109 · `entity` |
| 8 · `value` | 110 · `entity` |
| 110 · `velocity` | 111 · `a` |
| 108 · `result` | 111 · `scale` |
| 109 · `center` | 112 · `a` |
| 111 · `result` | 112 · `b` |
| 11 · `eyes` | 113 · `origin` |
| 112 · `result` | 114 · `a` |
| 11 · `eyes` | 114 · `b` |
| 114 · `result` | 113 · `direction` |
| 11 · `eyes` | 115 · `a` |
| 112 · `result` | 115 · `b` |
| 115 · `result` | 113 · `distance` |
| 113 · `hit` | 116 · `a` |
| 116 · `result` | 117 · `condition` |
| 112 · `result` | 119 · `a` |
| 11 · `eyes` | 119 · `b` |
| 11 · `eyes` | 120 · `origin` |
| 119 · `result` | 120 · `direction` |
| 118 · `out` | 121 · `amount` |
| 120 · `projectile` | 121 · `entity` |
| 122 · `position` | 124 · `position` |

[← Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Маятник возмездия →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
