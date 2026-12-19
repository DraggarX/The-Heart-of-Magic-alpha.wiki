# Начало заклинания

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Когда запускается

<a id="event-cast"></a>

#### При касте (`event.cast`)

_On Cast_

Срабатывает при использовании жезла.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

**В гримуаре** · [Защитный покров](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-01) · [Звёздный выстрел](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-02) · [Огненное копьё](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-03) · [Ледяные иглы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-04) · [Громовая сфера](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-05) · [Каменная пушка](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-06) · [Солнечный венец](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-07) · [Звездопад](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-08) · [Мальстрём](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-09) · [Небесный приговор](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-10) · [Око бездны](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-11) · [Ледяной трон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-12) · [Созвездие охотника](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-13) · [Маятник клинков](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-14) · [Отзвук](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-15) · [Сторожевая мина](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-16) · [Поле суда](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-17) · [Призменный бастион](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-18) · [Стеклянный страж](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-19) · [Обет феникса](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-20) · [Терновая мантия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-21) · [Поле стража](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-22) · [Звёздное убежище](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-23) · [Покров зеркал](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-24) · [Печать ответа](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-25) · [Обратная волна](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-26) · [Фонарь рудознатца](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-27) · [Певец жил](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-28) · [Ткач туннелей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-29) · [Жатвенная луна](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-30) · [Зелёный пульс](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-31) · [Песнь лесоруба](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-32) · [Дорога фонарей](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-33) · [Небесная лестница](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-34) · [Хранитель очага](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-35) · [Идущий по волнам](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-36) · [Путеводный скачок](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-37) · [Благословение кузнеца](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-38) · [Сухая земля](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-39) · [Попутный порыв](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-40) · [Звёздная охота](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-41) · [Расколотая дуэль](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-42) · [Маятник возмездия](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-43) · [Бастион переменного фронта](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-44) · [Грозовой загон](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-45)

<a id="event-channel"></a>

#### Пока удерживается (`event.channel`)

_While Channeling_

Срабатывает каждый тик, пока зажата кнопка использования.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

**Выходы:**

| Выход | Тип |
|---|---|
| заряд `charge` | Число |

<a id="event-release"></a>

#### При отпускании (`event.release`)

_On Release_

Срабатывает при отпускании; charge — сколько тиков держали.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

**Выходы:**

| Выход | Тип |
|---|---|
| заряд `charge` | Число |

<a id="event-read"></a>

#### При активации руны (`event.read`)

_On Rune Activation_

Срабатывает из руны, когда в её ядре хватает маны и заклинатель отнимает руку. Заклинание исходит от руны, в сторону, куда смотрел заклинатель.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

<a id="event-trap"></a>

#### При вторжении (`event.trap`)

_Intrusion_

Делает руну ловушкой. Когда ядро заряжено, руна ждёт и сама срабатывает на любого, кто войдёт в радиус, кроме автора. Каждый раз платит из ядра, а оно само не наполняется.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| радиус `radius` | Число | 4 |  |
| фильтр `filter` | Текст | living | живые, все, монстры, животные, игроки, предметы, снаряды, враги заклинателя, барьеры, лучи, иллюзии |

**Выходы:**

| Выход | Тип |
|---|---|
| жертва `victim` | Сущность (без провода = заклинатель) |
| где ◎ `position` | ◎ Позиция: место в мире, x y z |

<a id="event-rune-broken"></a>

#### При разрушении руны (`event.rune_broken`)

_When Broken_

Последнее слово сильной руны, от 5×5: срабатывает, когда её стирает, взрывает или неверно расшифровывает не автор. Причина: wiped, blast, gone или decipher.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

**Выходы:**

| Выход | Тип |
|---|---|
| разрушитель `breaker` | Сущность (без провода = заклинатель) |
| причина `cause` | Текст |
| где ◎ `position` | ◎ Позиция: место в мире, x y z |

<a id="event-rune-defused"></a>

#### Руна рядом обезврежена (`event.rune_defused`)

_Rune Defused Nearby_

Срабатывает, когда ждущую руну в радиусе расшифровывают и исправляют или стирают. «Кто» — тот, кто это сделал, если есть.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| радиус `radius` | Число | 16 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| кто `by` | Сущность (без провода = заклинатель) |
| где ◎ `position` | ◎ Позиция: место в мире, x y z |

<a id="event-worn-hurt"></a>

#### Когда носителя ранят (`event.worn_hurt`)

_When the Wearer Is Hurt_

Только в инкрустации на броне или украшении, за столом инкрустации. Срабатывает, когда того, кто это носит, ранят: «нападающий» — кто это сделал, если есть, «урон» — сколько.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

**Выходы:**

| Выход | Тип |
|---|---|
| нападающий `attacker` | Сущность (без провода = заклинатель) |
| урон `damage` | Число |

<a id="event-worn-strike"></a>

#### Когда носитель бьёт (`event.worn_strike`)

_When the Wearer Strikes_

Только в инкрустации на броне или украшении. Срабатывает, когда тот, кто это носит, бьёт кого-то сам.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

**Выходы:**

| Выход | Тип |
|---|---|
| цель `target` | Сущность (без провода = заклинатель) |
| урон `damage` | Число |

<a id="event-worn-pulse"></a>

#### Пока надето (`event.worn_pulse`)

_While Worn_

Только в инкрустации на броне или украшении. Срабатывает раз в столько секунд, пока это надето.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| интервал, с `seconds` | Число | 5 |  |

<a id="event-ward-break"></a>

#### При разрушении покрова (`event.ward_break`)

_On Vital Ward Break_

Срабатывает один раз, когда урон исчерпывает созданный этим заклинанием покров. Даёт носителя, атакующего, поглощённый урон и остаток. Истечение времени его не запускает. Действия этой ветки расходуют ресурсы заклинателя как обычно.

**Выполнение:** без входа ▶; выходы ▶ далее (`then`)

**Выходы:**

| Выход | Тип |
|---|---|
| цель `target` | Сущность (без провода = заклинатель) |
| нападающий `attacker` | Сущность (без провода = заклинатель) |
| поглощено `absorbed` | Число |
| остаток урона `overflow` | Число |

**В гримуаре** · [Защитный покров](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-01)


### Ожидание события

<a id="trigger-on"></a>

#### Триггер (`trigger.on`)

_Trigger_

Состояния и обнаружение срабатывают при новом переходе условия в истину; одна перезарядка не запускает повтор, пока условие остаётся истинным. Для поиска сущностей и снарядов рядом логический вход «Учитывать вне видимости» разрешает обнаружение сквозь стены (по умолчанию включён). Ждёт события, не останавливая заклинание: on_trigger срабатывает, когда оно случится. Длительность в секундах (0 — пока вы в игре), заряды — сколько раз сработает (0 — без ограничения). Порог: минимальный урон или высота падения, процент для здоровья и маны, блоки для падения в полёте. Сработавшее так заклинание стоит на 25% дороже. В hurt, attack и lethal работает «Отменить урон».

**Выполнение:** вход ▶; выходы ▶ далее (`then`), On trigger (`on_trigger`), в конце (`on_expire`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| Event `event` | Текст | hurt | получен урон, напасть, убийство, смертельный удар, мало здоровья, мало маны, прыжок, приземление, падение, присел, бег, сломан блок, поставлен блок, предмет применён, другое заклинание, сущность рядом, снаряд рядом, в воде, горит, ночь, дождь, попал снаряд, обжёгся, ранен магией, исцелён, поел, критический удар, телепорт, блок щитом, получен опыт, новый уровень, подобран предмет, использован блок, взаимодействие с существом, день, гроза, под землёй, в лаве, под водой, в воздухе, стоит на месте, голод, полное здоровье, много маны, темнота |
| Watch `watch` | Сущность (без провода = заклинатель) | Заклинатель |  |
| длительность, с `duration` | Число | 60 |  |
| Charges `charges` _(под «ещё»)_ | Число | 1 |  |
| перезарядка, с `cooldown` _(под «ещё»)_ | Число | 10 |  |
| Threshold `threshold` _(под «ещё»)_ | Число | 0 |  |
| радиус `radius` _(под «ещё»)_ | Число | 6 |  |
| фильтр `filter` _(под «ещё»)_ | Текст | living | живые, все, монстры, животные, игроки, предметы, снаряды, враги заклинателя, барьеры, лучи, иллюзии |
| цвет `color` _(под «ещё»)_ | Любое значение | #FFCC55 | цвет: палитра или #RRGGBB |
| учитывать вне видимости `include_unseen` _(под «ещё»)_ | Логическое | да |  |

**Выходы:**

| Выход | Тип |
|---|---|
| другой `other` | Сущность (без провода = заклинатель) |
| где ◎ `position` | ◎ Позиция: место в мире, x y z |
| урон `amount` | Число |

**В гримуаре** · [Стеклянный страж](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-19) · [Обет феникса](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-20) · [Печать ответа](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-25) · [Обратная волна](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Spell-26)

<a id="trigger-disarm"></a>

#### Снять триггеры (`trigger.disarm`)

_Disarm Triggers_

Убирает ждущие триггеры заклинателя; пустое событие убирает все.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| Event `event` | Текст | пусто |  |

<a id="trigger-count"></a>

#### Ждущие триггеры (`trigger.count`)

_Armed Triggers_

Сколько триггеров заклинателя взведено и ждёт.

**Чистая нода:** считает значение, когда его спрашивают, без порта выполнения.

**Выходы:**

| Выход | Тип |
|---|---|
| кол-во `count` | Число |

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
