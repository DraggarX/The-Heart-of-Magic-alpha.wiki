# Тьма и нежить

[Все разделы](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Как читать схему](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Editor)


### Тьма

Также здесь: [Смотреть на](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-look-at) (Существа), [Цель моба](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-set-target) (Существа), [Убрать сущность](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-remove) (Существа), [Флаг сущности](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-flag) (Существа)

### Подъём

<a id="necro-reanimate"></a>

#### Поднять павших (`necro.reanimate`)

_Wake the Fallen_

Умершие рядом за последнюю минуту встают и служат вам, дешевле, чем поднимать из ничего: нежить какой была, остальные зомби.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| где ◎ `center` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 12 |  |
| кол-во `count` | Число | 4 |  |
| длительность, с `seconds` | Число | 45 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| список `list` | Список |
| поднято `count_raised` | Число |

Также здесь: [Призвать](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes-entities#ent-summon) (Существа)


### Приказы

<a id="ent-command"></a>

#### Приказ призванным (`ent.command`)

_Order the Summoned_

Отдаёт приказ тем, кого вы призвали: мёртвым или духам.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Варианты** (вход `whom`):

- **Приказать мёртвым** (режим, цель, где, радиус) — Как приказ слугам, но слышит только ваша нежить, и с большего расстояния.
- **Приказать слугам** (режим, цель, где, радиус) — Все, кто служит вам рядом: следовать за вами, стоять на месте или напасть на цель. Без приказа держатся рядом и нападают на тех, с кем вы бьётесь.

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| кому `whom` | Текст | necro.order | Приказать мёртвым, Приказать слугам |
| режим `mode` | Текст | follow | следовать, стоять, напасть |
| цель `target` | Сущность (без провода = заклинатель) | Заклинатель |  |
| где ◎ `center` | ◎ Позиция: место в мире, x y z | под ногами заклинателя |  |
| радиус `radius` | Число | 48 |  |

**Выходы:**

| Выход | Тип |
|---|---|
| кол-во `count` | Число |


### Поглощение

<a id="necro-consume"></a>

#### Поглотить слугу (`necro.consume`)

_Consume Servant_

Ваша нежить рассыпается, и часть её силы приходит к вам маной.

**Выполнение:** вход ▶; выходы ▶ далее (`then`)

**Входы:**

| Вход | Тип | Без провода | Варианты |
|---|---|---|---|
| цель `mob` | Сущность (без провода = заклинатель) | Заклинатель |  |

**Выходы:**

| Выход | Тип |
|---|---|
| мана `mana` | Число |

---

[Главная](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Home) · [Справочник](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Nodes) · [Гримуар](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/Examples) · [Помощь](https://github.com/DraggarX/The-Heart-of-Magic-alpha/wiki/FAQ)
