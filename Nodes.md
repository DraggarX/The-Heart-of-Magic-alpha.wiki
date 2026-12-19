# Справочник нод

Выберите раздел или найдите идентификатор через Ctrl+F. Значок ▶ обозначает выполнение, ◎ — точку в мире, → — направление. В таблице «Без провода» указано, что получит вход без подключения. Внизу каждой карточки приведены схемы, где эта нода встречается.

| Раздел | Нод |
|---|---:|
| [Начало заклинания](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start) | 14 |
| [Порядок действий](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow) | 17 |
| [Снаряды, области, лучи](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers) | 15 |
| [Стихии: общее](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements) | 12 |
| [Существа](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities) | 32 |
| [Силы и гравитация](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces) | 18 |
| [Огонь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire) | 13 |
| [Земля](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-earth) | 9 |
| [Вода и лёд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water) | 8 |
| [Природа и яд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-nature) | 4 |
| [Ветер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind) | 16 |
| [Молния](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning) | 9 |
| [Свет](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light) | 8 |
| [Тьма и нежить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shadow) | 3 |
| [Чистая магия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arcane) | 6 |
| [Пространство](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-space) | 5 |
| [Редкая: кровь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-blood) | 8 |
| [Редкая: дух](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-spirit) | 8 |
| [Редкая: иная магия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-eldritch) | 7 |
| [Редкая: иллюзия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion) | 18 |
| [Инструмент проводника](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-tools) | 6 |
| [Магия оружия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms) | 30 |
| [Блоки и мир](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world) | 9 |
| [Предметы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-items) | 5 |
| [Вид и звук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look) | 6 |
| [Фигуры](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes) | 14 |
| [Значения](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data) | 10 |
| [Память](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory) | 5 |
| [Числа и логика](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math) | 36 |
| [Векторы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors) | 17 |
| [Списки](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists) | 15 |
| [Порядок на схеме](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-misc) | 3 |

## Начало заклинания

- [При касте](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-cast) · `event.cast`
- [Пока удерживается](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-channel) · `event.channel`
- [При отпускании](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-release) · `event.release`
- [При активации руны](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-read) · `event.read`
- [При вторжении](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-trap) · `event.trap`
- [При разрушении руны](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-rune-broken) · `event.rune_broken`
- [Руна рядом обезврежена](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-rune-defused) · `event.rune_defused`
- [Когда носителя ранят](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-worn-hurt) · `event.worn_hurt`
- [Когда носитель бьёт](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-worn-strike) · `event.worn_strike`
- [Пока надето](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-worn-pulse) · `event.worn_pulse`
- [При разрушении покрова](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#event-ward-break) · `event.ward_break`
- [Триггер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#trigger-on) · `trigger.on`
- [Снять триггеры](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#trigger-disarm) · `trigger.disarm`
- [Ждущие триггеры](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-start#trigger-count) · `trigger.count`

## Порядок действий

- [Если](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-branch) · `flow.branch`
- [Шанс](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-chance) · `flow.chance`
- [Выбор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-switch) · `flow.switch`
- [Повторить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-repeat) · `flow.repeat`
- [Для каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-foreach) · `flow.foreach`
- [Пока](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-while) · `flow.while`
- [Последовательность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-sequence) · `flow.sequence`
- [Раз в](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-every) · `flow.every`
- [Подождать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-wait) · `flow.wait`
- [Перезарядка жезла](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-cooldown) · `flow.cooldown`
- [Функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#event-custom) · `event.custom`
- [Вызвать функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-call) · `flow.call`
- [Вернуть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-return) · `flow.return`
- [Запустить функцию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-start) · `flow.start`
- [Разветвить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-fork) · `flow.fork`
- [Остановить поток](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-stop) · `flow.stop`
- [Остановить заклинание](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-flow#flow-stop-all) · `flow.stop_all`

## Снаряды, области, лучи

- [Создать снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-projectile) · `spell.projectile`
- [Создать луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-ray) · `spell.ray`
- [Создать область](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-area) · `spell.area`
- [Луч-объект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-beam) · `spell.beam`
- [Видимая форма](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-visual) · `spell.visual`
- [Напитать стихией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#elem-imbue) · `elem.imbue`
- [Носитель: полёт](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#carrier-motion) · `carrier.motion`
- [Носитель: попадания](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#carrier-hits) · `carrier.hits`
- [Кинетический удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#earth-kinetic) · `earth.kinetic`
- [Вид снаряда](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-appearance) · `spell.appearance`
- [Форма снаряда](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#spell-form) · `spell.form`
- [Каменный снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#recipe-stone) · `recipe.stone`
- [Самонаводящийся снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#recipe-homing) · `recipe.homing`
- [Прыгающий снаряд](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#recipe-bouncing) · `recipe.bouncing`
- [Огненный шар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-carriers#recipe-fireball) · `recipe.fireball`

## Стихии: общее

- [Стихийный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-hit) · `elem.hit`
- [Создать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-create) · `barrier.create`
- [Переместить барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-move) · `barrier.move`
- [Пространственный барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-space) · `barrier.space`
- [Убрать барьер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#barrier-remove) · `barrier.remove`
- [Сопротивление стихии](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-resist) · `elem.resist`
- [Стихия и местность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-terrain) · `elem.terrain`
- [Создать защитный покров](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#ward-create) · `ward.create`
- [Прочность покрова](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#ward-info) · `ward.info`
- [Восстановить покров](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#ward-restore) · `ward.restore`
- [Стихия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-info) · `elem.info`
- [Есть метка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-elements#elem-has-mark) · `elem.has_mark`

## Существа

- [Заклинатель](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ctx-caster) · `ctx.caster`
- [Сам](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ctx-self) · `ctx.self`
- [Ближайшая сущность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-nearest) · `ent.nearest`
- [Сущности в радиусе](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-in-radius) · `ent.in_radius`
- [Сведения о сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-position) · `ent.position`
- [Здоровье сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-vitals) · `ent.vitals`
- [Состояние сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-state) · `ent.state`
- [Тип сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-type) · `ent.type`
- [Имя сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-name) · `ent.name`
- [Есть эффект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-has-effect) · `ent.has_effect`
- [Подходит под фильтр](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-matches-filter) · `ent.matches_filter`
- [Лечение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-heal) · `ent.heal`
- [Насыщение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-food) · `ent.food`
- [Наложить эффект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-effect) · `ent.effect`
- [Снять эффект](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-clear-effect) · `ent.clear_effect`
- [Потушить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-extinguish) · `ent.extinguish`
- [Прибавка к атрибуту](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-attribute) · `ent.attribute`
- [Флаг сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-flag) · `ent.flag`
- [Телепортировать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-teleport) · `ent.teleport`
- [Смотреть на](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-look-at) · `ent.look_at`
- [Посадить верхом](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-mount) · `ent.mount`
- [Спешить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-dismount) · `ent.dismount`
- [Цель моба](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-set-target) · `ent.set_target`
- [Приручить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-tame) · `ent.tame`
- [Убрать сущность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-remove) · `ent.remove`
- [Призвать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-summon) · `ent.summon`
- [Ударить молнией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-lightning) · `ent.lightning`
- [Прикрепить поведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#spell-behaviour) · `spell.behaviour`
- [Убрать поведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#spell-remove-behaviour) · `spell.remove_behaviour`
- [Есть поведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#spell-has-behaviour) · `spell.has_behaviour`
- [Изменить урон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#spell-set-damage) · `spell.set_damage`
- [Отменить урон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#spell-cancel-damage) · `spell.cancel_damage`

## Силы и гравитация

- [Скорость](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#ent-velocity) · `ent.velocity`
- [Отбросить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#ent-knockback) · `ent.knockback`
- [Радиальная сила](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-radial) · `force.radial`
- [Вихревая сила](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-vortex) · `force.vortex`
- [Ветер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-wind) · `force.wind`
- [Бросок в точку](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-launch) · `force.launch`
- [Пружина / привязь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-spring) · `force.spring`
- [Орбита](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-orbit) · `force.orbit`
- [Парение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-hover) · `force.hover`
- [Повернуть к цели](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-steer) · `force.steer`
- [Носитель: наведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#carrier-homing) · `carrier.homing`
- [Торможение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-brake) · `force.brake`
- [Силовое поле](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-field) · `force.field`
- [Масштаб гравитации](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#grav-scale) · `grav.scale`
- [Направление гравитации](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#grav-direction) · `grav.direction`
- [Гравитация сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#grav-get) · `grav.get`
- [Прицел с гравитацией](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-aim) · `force.aim`
- [Точка на орбите](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-forces#force-orbit-point) · `force.orbit_point`

## Огонь

- [Наложить состояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#elem-state) · `elem.state`
- [Поджечь блок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-ignite-block) · `fire.ignite_block`
- [Горит ли](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-is-burning) · `fire.is_burning`
- [Угли](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-embers) · `fire.embers`
- [Огненный след](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-trail) · `fire.trail`
- [Перекинуться](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-spread) · `fire.spread`
- [Топливо](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-fuel) · `fire.fuel`
- [Закалка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-temper) · `fire.temper`
- [Усиление на время](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#elem-boost) · `elem.boost`
- [Взрыв](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#world-explode) · `world.explode`
- [Кумулятивная струя](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-jet) · `fire.jet`
- [Метеор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-meteor) · `fire.meteor`
- [Второе солнце](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-fire#fire-sun) · `fire.sun`

## Земля

- [Найти материал](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-earth#earth-find) · `earth.find`
- [Создать материал](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-earth#earth-make) · `earth.make`
- [Раздробить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-earth#earth-shatter) · `earth.shatter`
- [Превратить материал](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-earth#earth-transmute) · `earth.transmute`
- [Передвинуть блок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-earth#earth-move) · `earth.move`
- [Пика](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-earth#earth-spike) · `earth.spike`
- [Ряд пик](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-earth#earth-spike-line) · `earth.spike_line`
- [Поднять стену](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-earth#earth-wall) · `earth.wall`
- [Поднять гору](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-earth#earth-mountain) · `earth.mountain`

## Вода и лёд

- [Гейзер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water#water-geyser) · `water.geyser`
- [Водоворот](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water#water-whirl) · `water.whirl`
- [Осушить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water#water-drain) · `water.drain`
- [Жабры](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water#water-breath) · `water.breath`
- [Водяная струя](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water#water-jet) · `water.jet`
- [Ледяная тропа](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water#water-ice-path) · `water.ice_path`
- [Ледник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water#water-glacier) · `water.glacier`
- [Потоп](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-water#water-deluge) · `water.deluge`

## Природа и яд

- [Вырастить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-nature#block-bonemeal) · `block.bonemeal`
- [Сбор урожая](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-nature#nature-harvest) · `nature.harvest`
- [Забрать из инвентаря](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-nature#item-consume) · `item.consume`
- [Первобытный корень](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-nature#nature-primal-root) · `nature.primal_root`

## Ветер

- [Воздушный поток](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-flow) · `wind.flow`
- [Изогнуть поток](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-bend) · `wind.bend`
- [След ветра](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-trail) · `wind.trail`
- [Граница ветра](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-boundary) · `wind.boundary`
- [Обмен местами](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-swap) · `wind.swap`
- [Разведка ветром](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-survey) · `wind.survey`
- [Вакуумный удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-vacuum) · `wind.vacuum`
- [Печать порыва](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-seal) · `wind.seal`
- [Печать столкновения](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-collision) · `wind.collision`
- [Разделить порыв](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-split) · `wind.split`
- [Отнять ход](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-take) · `wind.take`
- [Вложить ход](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-give) · `wind.give`
- [Сбитый ритм](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-rhythm) · `wind.rhythm`
- [Заём дыхания](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-loan) · `wind.loan`
- [Общий вдох](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-shared) · `wind.shared`
- [Дыхание в запас](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-wind#wind-reserve) · `wind.reserve`

## Молния

- [Цепная молния](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-chain) · `lightning.chain`
- [Шаровая молния](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-ball) · `lightning.ball`
- [Дуга](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-arc) · `lightning.arc`
- [Перегрузка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-overload) · `lightning.overload`
- [Рывок молнии](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-dash) · `lightning.dash`
- [Гроза](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#lightning-storm) · `lightning.storm`
- [Задать погоду](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#world-weather) · `world.weather`
- [Вспышка экрана](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#anim-flash) · `anim.flash`
- [Тряска камеры](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lightning#anim-shake) · `anim.shake`

## Свет

- [В течение времени](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-over-time) · `anim.over_time`
- [Анимированный рисунок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-draw) · `anim.draw`
- [Плавно переместить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-move) · `anim.move`
- [Анимация размера](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-scale) · `anim.scale`
- [Вращать сущность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-spin) · `anim.spin`
- [Кривая плавности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-ease) · `anim.ease`
- [Смешать цвета](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-color-mix) · `anim.color_mix`
- [Жест](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-light#anim-gesture) · `anim.gesture`

## Тьма и нежить

- [Поднять павших](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shadow#necro-reanimate) · `necro.reanimate`
- [Приказ призванным](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shadow#ent-command) · `ent.command`
- [Поглотить слугу](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shadow#necro-consume) · `necro.consume`

## Чистая магия

- [Почуять руны](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arcane#rune-scan) · `rune.scan`
- [Пока действует печать башни](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arcane#event-tower-weather) · `event.tower_weather`
- [Визуальный слой башни](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arcane#tower-visual-field) · `tower.visual_field`
- [Защита печати башни](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arcane#tower-ward) · `tower.ward`
- [Обрушить башню](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arcane#tower-collapse) · `tower.collapse`
- [Зачаровать предмет в руке](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arcane#item-enchant) · `item.enchant`

## Пространство

- [Скачок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-space#space-blink) · `space.blink`
- [Поменять местами](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-space#space-swap) · `space.swap`
- [Портал](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-space#space-portal) · `space.portal`
- [Искривить пространство](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-space#space-warp) · `space.warp`
- [Чёрная дыра](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-space#space-black-hole) · `space.black_hole`

## Редкая: кровь

- [Чутьё крови](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-blood#blood-sense) · `blood.sense`
- [Вскипятить кровь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-blood#blood-boil) · `blood.boil`
- [Жертва](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-blood#blood-sacrifice) · `blood.sacrifice`
- [Кровавое копьё](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-blood#blood-spear) · `blood.spear`
- [Кровавый договор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-blood#blood-pact) · `blood.pact`
- [Выпить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-blood#blood-drain) · `blood.drain`
- [Багровая жатва](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-blood#blood-harvest) · `blood.harvest`
- [Кровная связь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-blood#blood-link) · `blood.link`

## Редкая: дух

- [Подчинить существо](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-spirit#spirit-bind) · `spirit.bind`
- [Отпустить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-spirit#spirit-release) · `spirit.release`
- [Мои слуги](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-spirit#spirit-servants) · `spirit.servants`
- [Послать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-spirit#spirit-goto) · `spirit.goto`
- [Дать наказ](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-spirit#spirit-stance) · `spirit.stance`
- [Спросить слугу](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-spirit#spirit-state) · `spirit.state`
- [Глаза фамильяра](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-spirit#spirit-sight) · `spirit.sight`
- [Отдать силу](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-spirit#spirit-mend) · `spirit.mend`

## Редкая: иная магия

- [Шаг в иное](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-eldritch#other-plane) · `other.plane`
- [В ином ли](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-eldritch#other-in-plane) · `other.in_plane`
- [Щупальце](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-eldritch#other-tentacle) · `other.tentacle`
- [Хватка бездны](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-eldritch#other-grasp) · `other.grasp`
- [Отголосок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-eldritch#other-echo) · `other.echo`
- [Взор насквозь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-eldritch#other-gaze) · `other.gaze`
- [Пробудить спящего](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-eldritch#other-sleeper) · `other.sleeper`

## Редкая: иллюзия

- [Двойник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-decoy) · `illusion.decoy`
- [Зеркальные образы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-mirror-images) · `illusion.mirror_images`
- [Призрачное войско](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-phantom-army) · `illusion.phantom_army`
- [Невидимость](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-vanish) · `illusion.vanish`
- [Мнимая смерть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-false-death) · `illusion.false_death`
- [Чужой облик](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-disguise) · `illusion.disguise`
- [Подмена обликов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-swap-look) · `illusion.swap_look`
- [Создать иллюзию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-create-terrain) · `illusion.create_terrain`
- [Развеять иллюзию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-dispel-terrain) · `illusion.dispel_terrain`
- [Ослепить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-blind) · `illusion.blind`
- [Дурнота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-nausea) · `illusion.nausea`
- [Ложный звук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-false-sound) · `illusion.false_sound`
- [Мираж](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-mirage) · `illusion.mirage`
- [Наваждение страха](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-fear) · `illusion.fear`
- [Морок дружбы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-charm) · `illusion.charm`
- [Смятение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-bewilder) · `illusion.bewilder`
- [Разоблачение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-reveal) · `illusion.reveal`
- [Наваждение ли](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-illusion#illusion-is-illusion) · `illusion.is_illusion`

## Инструмент проводника

- [Выработка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-tools#tool-mine) · `tool.mine`
- [Чутьё руды](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-tools#tool-ore-sense) · `tool.ore_sense`
- [Срубить дерево](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-tools#tool-fell) · `tool.fell`
- [Раскопать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-tools#tool-excavate) · `tool.excavate`
- [Жатва](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-tools#tool-harvest) · `tool.harvest`
- [Круговой удар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-tools#tool-sweep) · `tool.sweep`

## Магия оружия

- [При ударе](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#event-strike) · `event.strike`
- [При сражении насмерть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#event-slay) · `event.slay`
- [Волна клинка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#blade-wave) · `blade.wave`
- [Рывок клинка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#blade-dash) · `blade.dash`
- [Зачарованная кромка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#blade-edge) · `blade.edge`
- [Шквал порезов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#blade-flurry) · `blade.flurry`
- [Парирование](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#blade-parry) · `blade.parry`
- [Призрачные клинки](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#blade-phantom) · `blade.phantom`
- [Казнь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#blade-execute) · `blade.execute`
- [Кровоточащая рана](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#blade-bleed) · `blade.bleed`
- [Пронзающий выпад](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#blade-pierce) · `blade.pierce`
- [Метка дуэлянта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#blade-mark) · `blade.mark`
- [Призрачный меч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#blade-phantom-sword) · `blade.phantom_sword`
- [При рубке](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#event-hew) · `event.hew`
- [Раскол](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#axe-cleave) · `axe.cleave`
- [Землекол](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#axe-quake) · `axe.quake`
- [Сокрушение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#axe-shatter) · `axe.shatter`
- [Вихрь секиры](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#axe-whirl) · `axe.whirl`
- [Метательная секира](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#axe-throw) · `axe.throw`
- [Раскрошить броню](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#axe-sunder) · `axe.sunder`
- [Прыжок берсерка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#axe-leap) · `axe.leap`
- [Ярость берсерка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#axe-rage) · `axe.rage`
- [Разлом](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#axe-rend) · `axe.rend`
- [При выстреле](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#event-shot) · `event.shot`
- [При попадании стрелы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#event-arrow-hit) · `event.arrow_hit`
- [Взрывная стрела](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#arrow-explode) · `arrow.explode`
- [Всплеск стрелы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#arrow-burst) · `arrow.burst`
- [Расщепить стрелу](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#arrow-split) · `arrow.split`
- [Ливень стрел](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#arrow-rain) · `arrow.rain`
- [Стрела-крюк](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-arms#arrow-grapple) · `arrow.grapple`

## Блоки и мир

- [Луч](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-raycast) · `world.raycast`
- [Блок в точке](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-block-at) · `world.block_at`
- [У блока есть тег](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-block-tag) · `world.block_tag`
- [Высота поверхности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-surface) · `world.surface`
- [Сведения о мире](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#world-info) · `world.info`
- [Поставить блок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#block-set) · `block.set`
- [Сломать блок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#block-break) · `block.break`
- [Обрушить блок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#block-fall) · `block.fall`
- [Применить предмет к блоку](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-world#block-use-item) · `block.use_item`

## Предметы

- [Сведения о предмете](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-items#item-info) · `item.info`
- [Предмет в руке](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-items#item-held) · `item.held`
- [Результат плавки](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-items#item-smelted) · `item.smelted`
- [Количество в инвентаре](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-items#item-count-in-inv) · `item.count_in_inv`
- [Починить предмет в руке](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-items#item-repair) · `item.repair`

## Вид и звук

- [Частицы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-particle) · `fx.particle`
- [Линия частиц](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-line) · `fx.line`
- [Частицы по точкам](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-shape) · `fx.shape`
- [Взмах рукой](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-swing) · `fx.swing`
- [Звук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-sound) · `fx.sound`
- [Сообщение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-look#fx-message) · `fx.message`

## Фигуры

- [Точки: путь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-path) · `shape.path`
- [Точки: плоская фигура](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-flat) · `shape.flat`
- [Точки: объёмная фигура](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-solid) · `shape.solid`
- [Направления: конус](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-cone) · `shape.cone`
- [Направления: веер](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-fan) · `shape.fan`
- [Позиции блоков: куб](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-box) · `shape.box`
- [Позиции блоков: шар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-ball) · `shape.ball`
- [Фигура: в позиции блоков](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-to-blocks) · `shape.to_blocks`
- [Фигура: сдвиг](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-move) · `shape.move`
- [Фигура: поворот](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-rotate) · `shape.rotate`
- [Фигура: масштаб](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-scale) · `shape.scale`
- [Фигура: дрожание](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-jitter) · `shape.jitter`
- [Фигура: превращение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-morph) · `shape.morph`
- [Фигура: часть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-shapes#shape-slice) · `shape.slice`

## Значения

- [Число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#math-number) · `math.number`
- [Текст](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-text) · `data.text`
- [Логическое значение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-bool) · `data.bool`
- [Вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-vector) · `data.vector`
- [Цвет](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-color) · `data.color`
- [Блок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#world-block) · `world.block`
- [Предмет](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#item-make) · `item.make`
- [Название из игры](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#data-id) · `data.id`
- [Время заряда](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#ctx-charge) · `ctx.charge`
- [Мана заклинателя](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-data#ctx-mana) · `ctx.mana`

## Память

- [Задать переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-set) · `var.set`
- [Получить переменную](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-get) · `var.get`
- [Прибавить к переменной](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#var-add) · `var.add`
- [Запомнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#mem-set) · `mem.set`
- [Вспомнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-memory#mem-get) · `mem.get`

## Числа и логика

- [Сложить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-add) · `math.add`
- [Вычесть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-sub) · `math.sub`
- [Умножить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-mul) · `math.mul`
- [Разделить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-div) · `math.div`
- [Остаток](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-mod) · `math.mod`
- [Степень](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-pow) · `math.pow`
- [Корень](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-sqrt) · `math.sqrt`
- [Модуль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-abs) · `math.abs`
- [Минус](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-neg) · `math.neg`
- [Формула](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-expr) · `math.expr`
- [Математическая функция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-function) · `math.function`
- [Вниз](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-floor) · `math.floor`
- [Вверх](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-ceil) · `math.ceil`
- [Округлить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-round) · `math.round`
- [Минимум](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-min) · `math.min`
- [Максимум](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-max) · `math.max`
- [Ограничить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-clamp) · `math.clamp`
- [Интерполяция](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-lerp) · `math.lerp`
- [Синус (град)](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-sin) · `math.sin`
- [Косинус (град)](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-cos) · `math.cos`
- [Тангенс (град)](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-tan) · `math.tan`
- [Atan2](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-atan2) · `math.atan2`
- [Случайное число](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-random) · `math.random`
- [Сравнить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-compare) · `logic.compare`
- [Равно](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-eq) · `logic.eq`
- [Пусто?](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-is-null) · `logic.is_null`
- [И](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-and) · `logic.and`
- [Или](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-or) · `logic.or`
- [Искл. или](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-xor) · `logic.xor`
- [Не](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-not) · `logic.not`
- [Выбрать значение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#logic-select) · `logic.select`
- [Цвет RGB](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-rgb) · `math.rgb`
- [Цвет HSV](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#math-hsv) · `math.hsv`
- [Соединить текст](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#text-concat) · `text.concat`
- [Текст содержит](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#text-contains) · `text.contains`
- [Длина текста](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-math#text-length) · `text.length`

## Векторы

- [Создать вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-make) · `vec.make`
- [Разобрать вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-break) · `vec.break`
- [Направление из углов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-from-angles) · `vec.from_angles`
- [Случайное направление](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-random) · `vec.random`
- [Центр блока](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-block-center) · `vec.block_center`
- [Точка на луче](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-point-along) · `vec.point_along`
- [Сумма векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-add) · `vec.add`
- [Разность векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-sub) · `vec.sub`
- [Умножить вектор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-scale) · `vec.scale`
- [Нормализовать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-normalize) · `vec.normalize`
- [Скалярное произведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-dot) · `vec.dot`
- [Векторное произведение](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-cross) · `vec.cross`
- [Интерполяция векторов](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-lerp) · `vec.lerp`
- [Отразить](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-reflect) · `vec.reflect`
- [Повернуть вокруг оси](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-rotate) · `vec.rotate`
- [Длина вектора](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-length) · `vec.length`
- [Расстояние](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-vectors#vec-distance) · `vec.distance`

## Списки

- [Создать список](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-make) · `list.make`
- [Диапазон чисел](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-range) · `list.range`
- [Объединить списки](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-concat) · `list.concat`
- [Элемент списка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-get) · `list.get`
- [Размер списка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-size) · `list.size`
- [Список содержит](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-contains) · `list.contains`
- [Часть списка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-slice) · `list.slice`
- [Отобрать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-filter) · `list.filter`
- [Свести](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-sum-up) · `list.sum_up`
- [Взять у каждого](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-map) · `list.map`
- [Добавить в список](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-append) · `list.append`
- [Убрать из списка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-remove) · `list.remove`
- [Перемешать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-shuffle) · `list.shuffle`
- [Развернуть](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-reverse) · `list.reverse`
- [Сортировать по расстоянию](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-lists#list-sort-distance) · `list.sort_distance`

## Порядок на схеме

- [Комментарий](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-misc#misc-comment) · `misc.comment`
- [Перевалка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-misc#misc-reroute) · `misc.reroute`
- [Отладка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-misc#misc-print) · `misc.print`

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
