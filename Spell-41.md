# Звёздная охота

Наведитесь на существо (иначе — ближайший враг). Восемь секунд три верхние огневые точки чередуют выстрелы с упреждением. Сближающуюся цель тормозят, отступающую бьют сильнее. Стены перекрывают огонь; цель не меняется.

*Star Hunt* · 75 нод · 93 соединений

## Сборка

Добавьте по одной ноде на каждую строку. Номера различают копии одной ноды. Прочерк оставляет заводские значения. Ссылка на название открывает описание портов.

| № | Нода | Настройки |
|---:|---|---|
| 1 | [Комментарий](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-misc#misc-comment) (`misc.comment`) | `text` = `LOCK / Фиксация цели. FIRE / Три позиции; упреждение в блоках за тик; проверка стены перед каждым выстрелом.` |
| 2 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `distance` = `32` |
| 3 | [Здоровье сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-vitals) (`ent.vitals`) | — |
| 4 | [Ближайшая сущность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-nearest) (`ent.nearest`) | `radius` = `24`, `filter` = `enemies_of_caster` |
| 5 | [Выбрать значение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-select) (`logic.select`) | — |
| 6 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 7 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `target` |
| 8 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 9 | [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) (`var.set`) | `name` = `anchor` |
| 10 | [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) (`flow.call`) | `name` = `hunt` |
| 11 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `target` |
| 12 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 13 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 14 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 15 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `40.0` |
| 16 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.le` |
| 17 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 18 | [Функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#event-custom) (`event.custom`) | `name` = `hunt` |
| 19 | [Повторить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-repeat) (`flow.repeat`) | `count` = `8` |
| 20 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 21 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 22 | [Вернуть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-return) (`flow.return`) | — |
| 23 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.55` |
| 24 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 25 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 26 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 27 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 28 | [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) (`vec.normalize`) | — |
| 29 | [Скалярное произведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-dot) (`vec.dot`) | — |
| 30 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `-0.08` |
| 31 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 32 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 33 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 34 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `7.0` |
| 35 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.lt` |
| 36 | [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) (`logic.and`) | — |
| 37 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 38 | [Торможение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-brake) (`force.brake`) | `keep` = `0.35` |
| 39 | [Повторить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-repeat) (`flow.repeat`) | `count` = `3` |
| 40 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `120.0` |
| 41 | [Умножить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-mul) (`math.mul`) | — |
| 42 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `30.0` |
| 43 | [Сложить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-add) (`math.add`) | — |
| 44 | [Повернуть вокруг оси](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-rotate) (`vec.rotate`) | `a` = `4 0 0`, `axis` = `0 1 0` |
| 45 | [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) (`var.get`) | `name` = `anchor` |
| 46 | [Вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-vector) (`data.vector`) | `value` = `0 5 0` |
| 47 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 48 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 49 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 50 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 51 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `1.8` |
| 52 | [Разделить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-div) (`math.div`) | — |
| 53 | [Ограничить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-clamp) (`math.clamp`) | `min` = `0`, `max` = `20` |
| 54 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 55 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 56 | [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) (`vec.scale`) | — |
| 57 | [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) (`vec.add`) | — |
| 58 | [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) (`world.raycast`) | `hit_entities` = `false` |
| 59 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 60 | [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) (`vec.distance`) | — |
| 61 | [Не](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-not) (`logic.not`) | — |
| 62 | [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) (`flow.branch`) | — |
| 63 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `0.06` |
| 64 | [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) (`logic.compare`) | `op` = `logic.gt` |
| 65 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `6.0` |
| 66 | [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) (`math.number`) | `value` = `4.0` |
| 67 | [Выбрать значение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-select) (`logic.select`) | — |
| 68 | [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) (`vec.sub`) | — |
| 69 | [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) (`spell.projectile`) | `speed` = `1.8`, `lifetime` = `2.5`, `size` = `0.55`, `shape` = `star`, `color` = `#B7D8FF`, `trail` = `thom:glow` |
| 70 | [Напитать стихией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#elem-imbue) (`elem.imbue`) | `element` = `arcane` |
| 71 | [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) (`flow.sequence`) | — |
| 72 | [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) (`flow.wait`) | `ticks` = `0.15` |
| 73 | [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) (`ent.position`) | — |
| 74 | [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) (`event.cast`) | — |
| 75 | [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) (`spell.visual`) | `form` = `rune`, `size` = `3.6`, `duration` = `1.4`, `spin` = `6`, `color` = `#B7D8FF`, `color2` = `#FFFFFF` |

## Белые провода

| Откуда | Куда |
|---|---|
| 6 · `then` | 7 · `exec` |
| 7 · `then` | 9 · `exec` |
| 9 · `then` | 10 · `exec` |
| 18 · `then` | 19 · `exec` |
| 19 · `body` | 20 · `exec` |
| 20 · `then1` | 21 · `exec` |
| 21 · `false` | 22 · `exec` |
| 20 · `then2` | 23 · `exec` |
| 21 · `true` | 24 · `exec` |
| 24 · `then1` | 37 · `exec` |
| 37 · `true` | 38 · `exec` |
| 24 · `then2` | 39 · `exec` |
| 69 · `then` | 70 · `exec` |
| 62 · `true` | 69 · `exec` |
| 39 · `body` | 71 · `exec` |
| 71 · `then1` | 62 · `exec` |
| 71 · `then2` | 72 · `exec` |
| 74 · `then` | 75 · `exec` |

## Передача значений

| Откуда | Куда |
|---|---|
| 2 · `entity` | 3 · `entity` |
| 3 · `is_living` | 5 · `condition` |
| 2 · `entity` | 5 · `if_true` |
| 4 · `entity` | 5 · `if_false` |
| 5 · `result` | 7 · `value` |
| 8 · `position` | 9 · `value` |
| 11 · `value` | 12 · `entity` |
| 11 · `value` | 13 · `entity` |
| 13 · `center` | 14 · `a` |
| 8 · `center` | 14 · `b` |
| 14 · `result` | 16 · `a` |
| 15 · `out` | 16 · `b` |
| 12 · `alive` | 17 · `a` |
| 16 · `result` | 17 · `b` |
| 17 · `result` | 21 · `condition` |
| 11 · `value` | 25 · `entity` |
| 25 · `center` | 26 · `a` |
| 8 · `center` | 26 · `b` |
| 11 · `value` | 27 · `entity` |
| 26 · `result` | 28 · `a` |
| 27 · `velocity` | 29 · `a` |
| 28 · `result` | 29 · `b` |
| 29 · `result` | 31 · `a` |
| 30 · `out` | 31 · `b` |
| 11 · `value` | 32 · `entity` |
| 32 · `center` | 33 · `a` |
| 8 · `center` | 33 · `b` |
| 33 · `result` | 35 · `a` |
| 34 · `out` | 35 · `b` |
| 31 · `result` | 36 · `a` |
| 35 · `result` | 36 · `b` |
| 36 · `result` | 37 · `condition` |
| 11 · `value` | 38 · `target` |
| 39 · `index` | 41 · `a` |
| 40 · `out` | 41 · `b` |
| 41 · `result` | 43 · `a` |
| 42 · `out` | 43 · `b` |
| 43 · `result` | 44 · `degrees` |
| 45 · `value` | 47 · `a` |
| 46 · `out` | 47 · `b` |
| 47 · `result` | 48 · `a` |
| 44 · `result` | 48 · `b` |
| 11 · `value` | 49 · `entity` |
| 48 · `result` | 50 · `a` |
| 49 · `center` | 50 · `b` |
| 50 · `result` | 52 · `a` |
| 51 · `out` | 52 · `b` |
| 52 · `result` | 53 · `value` |
| 11 · `value` | 54 · `entity` |
| 11 · `value` | 55 · `entity` |
| 55 · `velocity` | 56 · `a` |
| 53 · `result` | 56 · `scale` |
| 54 · `center` | 57 · `a` |
| 56 · `result` | 57 · `b` |
| 48 · `result` | 58 · `origin` |
| 57 · `result` | 59 · `a` |
| 48 · `result` | 59 · `b` |
| 59 · `result` | 58 · `direction` |
| 48 · `result` | 60 · `a` |
| 57 · `result` | 60 · `b` |
| 60 · `result` | 58 · `distance` |
| 58 · `hit` | 61 · `a` |
| 61 · `result` | 62 · `condition` |
| 29 · `result` | 64 · `a` |
| 63 · `out` | 64 · `b` |
| 64 · `result` | 67 · `condition` |
| 65 · `out` | 67 · `if_true` |
| 66 · `out` | 67 · `if_false` |
| 57 · `result` | 68 · `a` |
| 48 · `result` | 68 · `b` |
| 48 · `result` | 69 · `origin` |
| 68 · `result` | 69 · `direction` |
| 67 · `result` | 70 · `amount` |
| 69 · `projectile` | 70 · `entity` |
| 73 · `position` | 75 · `position` |

[← Попутный порыв](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-40) · [Все схемы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Расколотая дуэль →](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42)

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
