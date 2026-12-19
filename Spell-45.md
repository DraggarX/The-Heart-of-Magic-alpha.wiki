# Грозовой загон

Наведитесь на землю. До двенадцати врагов стягиваются к общему центру, смачиваются и получают разряд после сбора. До трёх попыток на волну, три волны. Одиночный выживший получает снаряд с упреждением. Разряд поражает только выбранных врагов.

*Storm Corral* · 107 нод · 139 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Комментарий](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-misc#misc-comment) (`misc.comment`) | `text` = `GATHER / Снимок целей и их средняя позиция. Три попытки сбора; готовность проверяется после движения. DISCHARGE / Мокрые получают разряд без случайных цепей по союзникам.` |
| 2 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `distance` = `32`, `hit_entities` = `false` |
| 3 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 4 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `anchor` |
| 5 | [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) (`flow.call`) | `name` = `corral` |
| 6 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `anchor` |
| 7 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 8 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 9 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `40.0` |
| 10 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.le` |
| 11 | [Функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#event-custom) (`event.custom`) | `name` = `corral` |
| 12 | [Повторить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-repeat) (`flow.repeat`) | `count` = `3` |
| 13 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 14 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 15 | [Вернуть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-return) (`flow.return`) | — |
| 16 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.75` |
| 17 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 18 | [Сущности в радиусе](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-in-radius) (`ent.in_radius`) | `radius` = `12`, `filter` = `enemies_of_caster` |
| 19 | [Сортировать по расстоянию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-sort-distance) (`list.sort_distance`) | — |
| 20 | [Часть списка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-slice) (`list.slice`) | `count` = `12` |
| 21 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `victims` |
| 22 | [Размер списка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-size) (`list.size`) | — |
| 23 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `victims` |
| 24 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.0` |
| 25 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 26 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 27 | [Вернуть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-return) (`flow.return`) | — |
| 28 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `1.0` |
| 29 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 30 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 31 | [Элемент списка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-get) (`list.get`) | `index` = `0` |
| 32 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 33 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 34 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `1.8` |
| 35 | [Разделить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-div) (`math.div`) | — |
| 36 | [Ограничить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-clamp) (`math.clamp`) | `min` = `0`, `max` = `20` |
| 37 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 38 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 39 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 40 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 41 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `hit_entities` = `false` |
| 42 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 43 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 44 | [Не](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-not) (`logic.not`) | — |
| 45 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 46 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `8.0` |
| 47 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 48 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `1.8`, `lifetime` = `2.5`, `size` = `0.55`, `shape` = `star`, `color` = `#B7D8FF`, `trail` = `thom:glow` |
| 49 | [Напитать стихией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#elem-imbue) (`elem.imbue`) | `element` = `lightning` |
| 50 | [Вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-vector) (`data.vector`) | `value` = `0 0 0` |
| 51 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `sum` |
| 52 | [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) (`flow.call`) | `name` = `centroid` |
| 53 | [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) (`flow.call`) | `name` = `gather` |
| 54 | [Функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#event-custom) (`event.custom`) | `name` = `centroid` |
| 55 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 56 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `sum` |
| 57 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 58 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 59 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `sum` |
| 60 | [Разделить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-div) (`math.div`) | — |
| 61 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 62 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `center` |
| 63 | [Функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#event-custom) (`event.custom`) | `name` = `gather` |
| 64 | [Повторить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-repeat) (`flow.repeat`) | `count` = `3` |
| 65 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 66 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 67 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `center` |
| 68 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 69 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 70 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `3.0` |
| 71 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 72 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 73 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 74 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 75 | [Торможение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-brake) (`force.brake`) | `keep` = `0.4` |
| 76 | [Отбросить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#ent-knockback) (`ent.knockback`) | `strength` = `-0.75` |
| 77 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.6` |
| 78 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `scattered` |
| 79 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 80 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 81 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 82 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 83 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `4.0` |
| 84 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 85 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 86 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 87 | [Прибавить к переменной](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-add) (`var.add`) | `name` = `scattered`, `amount` = `1` |
| 88 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `scattered` |
| 89 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.le` |
| 90 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 91 | [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) (`flow.call`) | `name` = `discharge` |
| 92 | [Вернуть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-return) (`flow.return`) | — |
| 93 | [Функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#event-custom) (`event.custom`) | `name` = `discharge` |
| 94 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 95 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 96 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 97 | [Наложить эффект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-effect) (`ent.effect`) | `effect` = `thom:wet`, `seconds` = `3` |
| 98 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.2` |
| 99 | [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) (`flow.foreach`) | — |
| 100 | [Есть метка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-has-mark) (`elem.has_mark`) | `mark` = `wet` |
| 101 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 102 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 103 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 104 | [Цепная молния](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-chain) (`lightning.chain`) | `amount` = `7`, `jumps` = `0`, `range` = `1` |
| 105 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 106 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 107 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#B7D8FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 3 · `then` | 4 · `exec` |
| 4 · `then` | 5 · `exec` |
| 11 · `then` | 12 · `exec` |
| 12 · `body` | 13 · `exec` |
| 13 · `then1` | 14 · `exec` |
| 14 · `false` | 15 · `exec` |
| 13 · `then2` | 16 · `exec` |
| 14 · `true` | 17 · `exec` |
| 17 · `then1` | 21 · `exec` |
| 17 · `then2` | 26 · `exec` |
| 26 · `false` | 27 · `exec` |
| 26 · `true` | 30 · `exec` |
| 30 · `false` | 45 · `exec` |
| 48 · `then` | 49 · `exec` |
| 45 · `true` | 48 · `exec` |
| 30 · `true` | 51 · `exec` |
| 51 · `then` | 52 · `exec` |
| 52 · `then` | 53 · `exec` |
| 54 · `then` | 55 · `exec` |
| 55 · `body` | 59 · `exec` |
| 55 · `done` | 62 · `exec` |
| 63 · `then` | 64 · `exec` |
| 64 · `body` | 65 · `exec` |
| 65 · `then1` | 66 · `exec` |
| 66 · `body` | 74 · `exec` |
| 74 · `true` | 75 · `exec` |
| 75 · `then` | 76 · `exec` |
| 65 · `then2` | 77 · `exec` |
| 65 · `then3` | 78 · `exec` |
| 65 · `then4` | 79 · `exec` |
| 79 · `body` | 86 · `exec` |
| 86 · `true` | 87 · `exec` |
| 65 · `then5` | 90 · `exec` |
| 90 · `true` | 91 · `exec` |
| 91 · `then` | 92 · `exec` |
| 93 · `then` | 94 · `exec` |
| 94 · `body` | 96 · `exec` |
| 96 · `true` | 97 · `exec` |
| 94 · `done` | 98 · `exec` |
| 98 · `then` | 99 · `exec` |
| 99 · `body` | 103 · `exec` |
| 103 · `true` | 104 · `exec` |
| 106 · `then` | 107 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 2 · `position` | 4 · `value` |
| 6 · `value` | 8 · `a` |
| 7 · `center` | 8 · `b` |
| 8 · `result` | 10 · `a` |
| 9 · `out` | 10 · `b` |
| 10 · `result` | 14 · `condition` |
| 6 · `value` | 18 · `center` |
| 18 · `entities` | 19 · `list` |
| 6 · `value` | 19 · `from` |
| 19 · `list` | 20 · `list` |
| 20 · `list` | 21 · `value` |
| 23 · `value` | 22 · `list` |
| 22 · `size` | 25 · `a` |
| 24 · `out` | 25 · `b` |
| 25 · `result` | 26 · `condition` |
| 22 · `size` | 29 · `a` |
| 28 · `out` | 29 · `b` |
| 29 · `result` | 30 · `condition` |
| 23 · `value` | 31 · `list` |
| 31 · `element` | 32 · `entity` |
| 7 · `eyes` | 33 · `a` |
| 32 · `center` | 33 · `b` |
| 33 · `result` | 35 · `a` |
| 34 · `out` | 35 · `b` |
| 35 · `result` | 36 · `value` |
| 31 · `element` | 37 · `entity` |
| 31 · `element` | 38 · `entity` |
| 38 · `velocity` | 39 · `a` |
| 36 · `result` | 39 · `scale` |
| 37 · `center` | 40 · `a` |
| 39 · `result` | 40 · `b` |
| 7 · `eyes` | 41 · `origin` |
| 40 · `result` | 42 · `a` |
| 7 · `eyes` | 42 · `b` |
| 42 · `result` | 41 · `direction` |
| 7 · `eyes` | 43 · `a` |
| 40 · `result` | 43 · `b` |
| 43 · `result` | 41 · `distance` |
| 41 · `hit` | 44 · `a` |
| 44 · `result` | 45 · `condition` |
| 40 · `result` | 47 · `a` |
| 7 · `eyes` | 47 · `b` |
| 7 · `eyes` | 48 · `origin` |
| 47 · `result` | 48 · `direction` |
| 46 · `out` | 49 · `amount` |
| 48 · `projectile` | 49 · `entity` |
| 50 · `out` | 51 · `value` |
| 23 · `value` | 55 · `list` |
| 55 · `element` | 57 · `entity` |
| 56 · `value` | 58 · `a` |
| 57 · `center` | 58 · `b` |
| 58 · `result` | 59 · `value` |
| 28 · `out` | 60 · `a` |
| 22 · `size` | 60 · `b` |
| 56 · `value` | 61 · `a` |
| 60 · `result` | 61 · `scale` |
| 61 · `result` | 62 · `value` |
| 23 · `value` | 66 · `list` |
| 66 · `element` | 68 · `entity` |
| 68 · `center` | 69 · `a` |
| 67 · `value` | 69 · `b` |
| 69 · `result` | 71 · `a` |
| 70 · `out` | 71 · `b` |
| 66 · `element` | 72 · `entity` |
| 72 · `alive` | 73 · `a` |
| 71 · `result` | 73 · `b` |
| 73 · `result` | 74 · `condition` |
| 66 · `element` | 75 · `target` |
| 66 · `element` | 76 · `target` |
| 67 · `value` | 76 · `from` |
| 24 · `out` | 78 · `value` |
| 23 · `value` | 79 · `list` |
| 79 · `element` | 80 · `entity` |
| 79 · `element` | 81 · `entity` |
| 81 · `center` | 82 · `a` |
| 67 · `value` | 82 · `b` |
| 82 · `result` | 84 · `a` |
| 83 · `out` | 84 · `b` |
| 80 · `alive` | 85 · `a` |
| 84 · `result` | 85 · `b` |
| 85 · `result` | 86 · `condition` |
| 88 · `value` | 89 · `a` |
| 24 · `out` | 89 · `b` |
| 89 · `result` | 90 · `condition` |
| 23 · `value` | 94 · `list` |
| 94 · `element` | 95 · `entity` |
| 95 · `alive` | 96 · `condition` |
| 94 · `element` | 97 · `target` |
| 23 · `value` | 99 · `list` |
| 99 · `element` | 100 · `target` |
| 99 · `element` | 101 · `entity` |
| 101 · `alive` | 102 · `a` |
| 100 · `result` | 102 · `b` |
| 102 · `result` | 103 · `condition` |
| 99 · `element` | 104 · `target` |
| 105 · `position` | 107 · `position` |

[← Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
