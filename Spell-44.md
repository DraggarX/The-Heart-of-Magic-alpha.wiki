# Бастион переменного фронта

Двенадцать секунд защищает место каста. Ищет опасные снаряды, поворачивает три физических щита к ближайшей угрозе, иначе — к ближайшему врагу. Тыл открыт. При малой мане боковые щиты убираются. Держитесь рядом с опорой; щиты задерживают и ваши выстрелы.

*Shifting Front Bastion* · 128 нод · 185 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Комментарий](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-misc#misc-comment) (`misc.comment`) | `text` = `ANCHOR / Защищается место каста. THREATS / Только сближающиеся траектории; тыл оставлен для выхода. Малая мана отключает боковые секции.` |
| 2 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 3 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 4 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `anchor` |
| 5 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `facing` |
| 6 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `1.0` |
| 7 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `sides` |
| 8 | [Повернуть вокруг оси](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-rotate) (`vec.rotate`) | `axis` = `0 1 0`, `degrees` = `-60` |
| 9 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `facing` |
| 10 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `anchor` |
| 11 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `3.5` |
| 12 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 13 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 14 | [Создать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-create) (`barrier.create`) | `shape` = `polygon`, `corners` = `4`, `radius` = `2.7`, `durability` = `32.0`, `physical` = `true` |
| 15 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `panel0` |
| 16 | [Повернуть вокруг оси](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-rotate) (`vec.rotate`) | `axis` = `0 1 0`, `degrees` = `0` |
| 17 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 18 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 19 | [Создать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-create) (`barrier.create`) | `shape` = `polygon`, `corners` = `4`, `radius` = `2.7`, `durability` = `32.0`, `physical` = `true` |
| 20 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `panel1` |
| 21 | [Повернуть вокруг оси](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-rotate) (`vec.rotate`) | `axis` = `0 1 0`, `degrees` = `60` |
| 22 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 23 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 24 | [Создать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-create) (`barrier.create`) | `shape` = `polygon`, `corners` = `4`, `radius` = `2.7`, `durability` = `32.0`, `physical` = `true` |
| 25 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `panel2` |
| 26 | [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) (`flow.call`) | `name` = `bastion` |
| 27 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 28 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `panel0` |
| 29 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 30 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `panel1` |
| 31 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 32 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `panel2` |
| 33 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 34 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `12.5` |
| 35 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 36 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 37 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 38 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 39 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `8.0` |
| 40 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 41 | [Функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#event-custom) (`event.custom`) | `name` = `bastion` |
| 42 | [Повторить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-repeat) (`flow.repeat`) | `count` = `24` |
| 43 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 44 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 45 | [Вернуть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-return) (`flow.return`) | — |
| 46 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.5` |
| 47 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 48 | [Ближайшая сущность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-nearest) (`ent.nearest`) | `radius` = `24`, `filter` = `enemies_of_caster` |
| 49 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 50 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 51 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 52 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 53 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `facing` |
| 54 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `1000.0` |
| 55 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `nearest` |
| 56 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 57 | [Сущности в радиусе](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-in-radius) (`ent.in_radius`) | `radius` = `24`, `filter` = `projectiles` |
| 58 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 59 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 60 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 61 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 62 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 63 | [Скалярное произведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-dot) (`vec.dot`) | — |
| 64 | [Скалярное произведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-dot) (`vec.dot`) | — |
| 65 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `-1.0` |
| 66 | [Умножить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-mul) (`math.mul`) | — |
| 67 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.001` |
| 68 | [Максимум](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-max) (`math.max`) | — |
| 69 | [Разделить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-div) (`math.div`) | — |
| 70 | [Длина вектора](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-length) (`vec.length`) | — |
| 71 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 72 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 73 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `-0.01` |
| 74 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 75 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `30.0` |
| 76 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.le` |
| 77 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `3.0` |
| 78 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 79 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 80 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 81 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `nearest` |
| 82 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 83 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 84 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 85 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `nearest` |
| 86 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 87 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 88 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 89 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `facing` |
| 90 | [Мана заклинателя](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#ctx-mana) (`ctx.mana`) | — |
| 91 | [Мана заклинателя](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#ctx-mana) (`ctx.mana`) | — |
| 92 | [Максимум](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-max) (`math.max`) | — |
| 93 | [Разделить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-div) (`math.div`) | — |
| 94 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.25` |
| 95 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 96 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `sides` |
| 97 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.0` |
| 98 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 99 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 100 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 101 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 102 | [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) (`barrier.remove`) | — |
| 103 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `sides` |
| 104 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 105 | [Повернуть вокруг оси](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-rotate) (`vec.rotate`) | `axis` = `0 1 0`, `degrees` = `-60` |
| 106 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 107 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 108 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 109 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 110 | [Переместить барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-move) (`barrier.move`) | `seconds` = `0.2` |
| 111 | [Повернуть вокруг оси](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-rotate) (`vec.rotate`) | `axis` = `0 1 0`, `degrees` = `0` |
| 112 | [Логическое значение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-bool) (`data.bool`) | `value` = `true` |
| 113 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 114 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 115 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 116 | [Переместить барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-move) (`barrier.move`) | `seconds` = `0.2` |
| 117 | [Повернуть вокруг оси](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-rotate) (`vec.rotate`) | `axis` = `0 1 0`, `degrees` = `60` |
| 118 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 119 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 120 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 121 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 122 | [Переместить барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-move) (`barrier.move`) | `seconds` = `0.2` |
| 123 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 124 | [Сущности в радиусе](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-in-radius) (`ent.in_radius`) | `radius` = `3`, `filter` = `enemies_of_caster` |
| 125 | [Отбросить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#ent-knockback) (`ent.knockback`) | `strength` = `0.5` |
| 126 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 127 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 128 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#B266FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 2 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 5 · `then` | 7 · `exec` |
| 7 · `then` | 14 · `exec` |
| 14 · `then` | 15 · `exec` |
| 15 · `then` | 19 · `exec` |
| 19 · `then` | 20 · `exec` |
| 20 · `then` | 24 · `exec` |
| 24 · `then` | 25 · `exec` |
| 25 · `then` | 26 · `exec` |
| 26 · `then` | 27 · `exec` |
| 27 · `then` | 29 · `exec` |
| 29 · `then` | 31 · `exec` |
| 33 · `then` | 34 · `exec` |
| 34 · `then` | 35 · `exec` |
| 35 · `then` | 36 · `exec` |
| 36 · `then` | 37 · `exec` |
| 41 · `then` | 42 · `exec` |
| 42 · `body` | 43 · `exec` |
| 43 · `then1` | 44 · `exec` |
| 44 · `false` | 45 · `exec` |
| 43 · `then2` | 46 · `exec` |
| 44 · `true` | 47 · `exec` |
| 47 · `then1` | 49 · `exec` |
| 49 · `true` | 53 · `exec` |
| 47 · `then2` | 55 · `exec` |
| 47 · `then3` | 56 · `exec` |
| 56 · `body` | 84 · `exec` |
| 84 · `true` | 85 · `exec` |
| 85 · `then` | 89 · `exec` |
| 47 · `then4` | 100 · `exec` |
| 100 · `true` | 101 · `exec` |
| 101 · `then` | 102 · `exec` |
| 102 · `then` | 103 · `exec` |
| 47 · `then5` | 104 · `exec` |
| 104 · `then1` | 107 · `exec` |
| 107 · `true` | 110 · `exec` |
| 104 · `then2` | 113 · `exec` |
| 113 · `true` | 116 · `exec` |
| 104 · `then3` | 119 · `exec` |
| 119 · `true` | 122 · `exec` |
| 47 · `then6` | 123 · `exec` |
| 123 · `body` | 125 · `exec` |
| 127 · `then` | 128 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 3 · `center` | 4 · `value` |
| 3 · `look` | 5 · `value` |
| 6 · `out` | 7 · `value` |
| 9 · `value` | 8 · `a` |
| 8 · `result` | 12 · `a` |
| 11 · `out` | 12 · `scale` |
| 10 · `value` | 13 · `a` |
| 12 · `result` | 13 · `b` |
| 13 · `result` | 14 · `center` |
| 8 · `result` | 14 · `normal` |
| 14 · `barrier` | 15 · `value` |
| 9 · `value` | 16 · `a` |
| 16 · `result` | 17 · `a` |
| 11 · `out` | 17 · `scale` |
| 10 · `value` | 18 · `a` |
| 17 · `result` | 18 · `b` |
| 18 · `result` | 19 · `center` |
| 16 · `result` | 19 · `normal` |
| 19 · `barrier` | 20 · `value` |
| 9 · `value` | 21 · `a` |
| 21 · `result` | 22 · `a` |
| 11 · `out` | 22 · `scale` |
| 10 · `value` | 23 · `a` |
| 22 · `result` | 23 · `b` |
| 23 · `result` | 24 · `center` |
| 21 · `result` | 24 · `normal` |
| 24 · `barrier` | 25 · `value` |
| 28 · `value` | 27 · `barrier` |
| 30 · `value` | 29 · `barrier` |
| 32 · `value` | 31 · `barrier` |
| 28 · `value` | 35 · `barrier` |
| 30 · `value` | 36 · `barrier` |
| 32 · `value` | 37 · `barrier` |
| 10 · `value` | 38 · `a` |
| 3 · `center` | 38 · `b` |
| 38 · `result` | 40 · `a` |
| 39 · `out` | 40 · `b` |
| 40 · `result` | 44 · `condition` |
| 10 · `value` | 48 · `center` |
| 48 · `found` | 49 · `condition` |
| 48 · `entity` | 50 · `entity` |
| 50 · `center` | 51 · `a` |
| 10 · `value` | 51 · `b` |
| 51 · `result` | 52 · `a` |
| 52 · `result` | 53 · `value` |
| 54 · `out` | 55 · `value` |
| 10 · `value` | 57 · `center` |
| 57 · `entities` | 56 · `list` |
| 56 · `element` | 58 · `entity` |
| 58 · `center` | 59 · `a` |
| 10 · `value` | 59 · `b` |
| 56 · `element` | 60 · `entity` |
| 60 · `center` | 61 · `a` |
| 10 · `value` | 61 · `b` |
| 56 · `element` | 62 · `entity` |
| 61 · `result` | 63 · `a` |
| 62 · `velocity` | 63 · `b` |
| 62 · `velocity` | 64 · `a` |
| 62 · `velocity` | 64 · `b` |
| 63 · `result` | 66 · `a` |
| 65 · `out` | 66 · `b` |
| 64 · `result` | 68 · `a` |
| 67 · `out` | 68 · `b` |
| 66 · `result` | 69 · `a` |
| 68 · `result` | 69 · `b` |
| 62 · `velocity` | 71 · `a` |
| 69 · `result` | 71 · `scale` |
| 61 · `result` | 72 · `a` |
| 71 · `result` | 72 · `b` |
| 72 · `result` | 70 · `a` |
| 63 · `result` | 74 · `a` |
| 73 · `out` | 74 · `b` |
| 69 · `result` | 76 · `a` |
| 75 · `out` | 76 · `b` |
| 70 · `result` | 78 · `a` |
| 77 · `out` | 78 · `b` |
| 76 · `result` | 79 · `a` |
| 78 · `result` | 79 · `b` |
| 74 · `result` | 80 · `a` |
| 79 · `result` | 80 · `b` |
| 59 · `result` | 82 · `a` |
| 81 · `value` | 82 · `b` |
| 80 · `result` | 83 · `a` |
| 82 · `result` | 83 · `b` |
| 83 · `result` | 84 · `condition` |
| 59 · `result` | 85 · `value` |
| 56 · `element` | 86 · `entity` |
| 86 · `center` | 87 · `a` |
| 10 · `value` | 87 · `b` |
| 87 · `result` | 88 · `a` |
| 88 · `result` | 89 · `value` |
| 91 · `max` | 92 · `a` |
| 6 · `out` | 92 · `b` |
| 90 · `mana` | 93 · `a` |
| 92 · `result` | 93 · `b` |
| 93 · `result` | 95 · `a` |
| 94 · `out` | 95 · `b` |
| 96 · `value` | 98 · `a` |
| 97 · `out` | 98 · `b` |
| 95 · `result` | 99 · `a` |
| 98 · `result` | 99 · `b` |
| 99 · `result` | 100 · `condition` |
| 28 · `value` | 101 · `barrier` |
| 32 · `value` | 102 · `barrier` |
| 97 · `out` | 103 · `value` |
| 9 · `value` | 105 · `a` |
| 96 · `value` | 106 · `a` |
| 97 · `out` | 106 · `b` |
| 106 · `result` | 107 · `condition` |
| 105 · `result` | 108 · `a` |
| 11 · `out` | 108 · `scale` |
| 10 · `value` | 109 · `a` |
| 108 · `result` | 109 · `b` |
| 28 · `value` | 110 · `barrier` |
| 109 · `result` | 110 · `position` |
| 105 · `result` | 110 · `normal` |
| 9 · `value` | 111 · `a` |
| 112 · `out` | 113 · `condition` |
| 111 · `result` | 114 · `a` |
| 11 · `out` | 114 · `scale` |
| 10 · `value` | 115 · `a` |
| 114 · `result` | 115 · `b` |
| 30 · `value` | 116 · `barrier` |
| 115 · `result` | 116 · `position` |
| 111 · `result` | 116 · `normal` |
| 9 · `value` | 117 · `a` |
| 96 · `value` | 118 · `a` |
| 97 · `out` | 118 · `b` |
| 118 · `result` | 119 · `condition` |
| 117 · `result` | 120 · `a` |
| 11 · `out` | 120 · `scale` |
| 10 · `value` | 121 · `a` |
| 120 · `result` | 121 · `b` |
| 32 · `value` | 122 · `barrier` |
| 121 · `result` | 122 · `position` |
| 117 · `result` | 122 · `normal` |
| 10 · `value` | 124 · `center` |
| 124 · `entities` | 123 · `list` |
| 123 · `element` | 125 · `target` |
| 10 · `value` | 125 · `from` |
| 126 · `position` | 128 · `position` |

[← Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Грозовой загон →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
