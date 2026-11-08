# godot-tutorial-part1 ... part5 (Pixel Dungeon)

Репозитории:
- https://github.com/studioigor/godot-tutorial-part1
- https://github.com/studioigor/godot-tutorial-part2
- https://github.com/studioigor/godot-tutorial-part3
- https://github.com/studioigor/godot-tutorial-part4
- https://github.com/studioigor/godot-tutorial-part5

Источник: клоны в `scratchpad/src/godot-tutorial-part{1..5}` (README, `project.godot`, все `.gd` и `.tscn`; папка `assets` смотрена по именам). Видео-туториалов в репозиториях нет, они на канале https://www.youtube.com/@studioigor.

Пересказ своими словами; оригинал — по ссылке выше; права на исходные материалы принадлежат автору репозитория.

## 1. Что это и зачем

Пять снимков одного проекта "Pixel Dungeon" - рогалик на Godot 4.5 (GDScript, рендерер GL Compatibility) по туториалу канала "Студия Игор". Каждый репозиторий - состояние проекта после очередной части видеоуроков; можно открыть любой снимок и сразу запустить (`project.godot`, F5).

README во всех пяти почти идентичный (отличается одна строка с номером части):

README во всех пяти репозиториях почти одинаковый (меняется только номер части): заголовок "Pixel Dungeon", описание "roguelike на Godot 4.5 по туториалу канала", раздел технологий (Godot 4.5, GDScript) и запуск (установить Godot 4, открыть `project.godot`, нажать F5).

Путаница с нумерацией, которую стоит знать: репозиторий и номер части в README не совпадают.

| Репозиторий | В README написано | Коммит (дата) |
|---|---|---|
| godot-tutorial-part1 | 1-я часть | `6e564fa` 2026-01-30 "Update README.md" |
| godot-tutorial-part2 | 2-я часть | `5354be1` 2026-01-30 "Update README.md" |
| godot-tutorial-part3 | 5-я часть | `b01998b` 2026-01-30 "Tutorial part 3" |
| godot-tutorial-part4 | 6-я часть | `3a7a83c` 2026-02-01 "Tutorial part 4" |
| godot-tutorial-part5 | 7-я часть | `0c87751` 2026-02-07 "Tutorial part 5" |

То есть part3-5 соответствуют частям видео 5, 6, 7, а видео 3 и 4 (между part2 и part3) в репозитории отдельных снимков не имеют: что именно рассматривалось в частях 3-4 по коду неизвестно (по diff между part2 и part3 за один шаг добавлены бой, враги, ловушки, эффекты, выход на game over, то есть там несколько частей урока сразу). Это моё наблюдение по diff, подтверждения автора нет.

## 2. Подход и процесс

Каждая часть = накопительный снимок: код предыдущей части плюс новая тема. Ниже сравнение по файлам (diff между снимками).

| Снимок | Скриптов `.gd` (строк всего в `scripts/`) | Автозагрузки (autoload) | Новое |
|---|---|---|---|
| part1 | 2 (62 строки) | нет | движение, смена уровней |
| part2 | 10 в `scripts/` + `scenes/pickup_fx.gd` (588 строк в `scripts/`) | `GM` | квесты, NPC, предметы |
| part3 | 18 (1185) | `GM`, `Effects` | бой, враги, ловушки, здоровье |
| part4 | 19 (1298) | `GM`, `Effects`, `AudioManager` | звук и музыка, панель квеста |
| part5 | 20 (1357) | + `NpcContextStore` | NPC с LLM-диалогом, цепочка квестов |

Общие архитектурные решения проекта (из кода):

- Один `project.godot`, разрешение окна 640 (низкое, пиксель-арт), GL Compatibility.
- Сцены: `level_1.tscn`, `level_2.tscn`, `tile_map.tscn`, `torch.tscn`, затем `player.tscn`, `enemy.tscn`, `trap.tscn`, `hitbox.tscn`, `hurtbox.tscn`, `health_bar.tscn`, `death_effect.tscn`, `item.tscn`, `bone.tscn`, `quest_hud.tscn`, `pickup_fx.tscn`.
- Данные квестов - ресурсы Godot (`.tres`): `quest_1.tres` (QuestResource) и `quest_1_goal.tres` (QuestGoalResource).
- Глобальное состояние в одном автозагружаемом синглтоне `GM` (GameManager) с сигналами.
- Бой по паре `Hitbox`/`Hurtbox` (`Area2D`, отдельные сцены).

## 3. Промпты и задания

Промптов и ТЗ в репозиториях нет: это туториал, а не сравнение моделей. Содержание уроков известно только из кода. Единственные "промпты" в проекте — системные тексты NPC в part5; ниже их пересказ.

### part5: промпты LLM-NPC (из `scenes/level_1.tscn`)

Конфигурация скелета-NPC в `scenes/level_1.tscn` состоит из четырёх частей:

- `state`: один флаг `quest_done`, сначала `false`.
- `prompts`: две версии системного текста. Версия `default`: скелет в тёмном подземелье потерял любимую "счастливую косточку" и расстроен; какую именно, точно не помнит, но уверен, что она особенная; если путник предлагает помощь, просит найти её; говорит короткими фразами по 1-2 предложения. Версия `quest_done`: путник вернул кость, скелет счастлив и благодарен, говорит так же коротко; хочет рассказать про тролля, который охраняет сокровища на уровне -2, и в благодарность отдаёт ключ от сокровищницы.
- `quests`: для `default` указан квест `find_bone`.
- `rewards`: для `quest_done` указана награда `bone_returned`.

Идея: по флагам в `state` выбирается нужный промпт ("default" или "quest_done"); сервер в ответ может вернуть `quest` или `reward`, которые игра превращает в сигналы.

Квест в `quests/quest_1.tres` написан по-русски в юмористическом тоне. Название обыгрывает просьбу не трогать чужие кости, описание — скелет потерял "счастливую косточку" (какую именно, он не помнит, но спорит уверенно), игроку придётся обыскать подземелье и найти единственную особенную кость, и да, это квест.

### part5: контракт LLM-клиента (`scripts/OpenLlmNpc.gd`)

Заголовочный комментарий скрипта описывает использование в четыре шага: добавить узел `OpenLlmNpc` в сцену; настроить в Инспекторе `base_url`, `state`, `prompts`, `quests`, `rewards`; вызвать `say(...)` для реплики; подключить сигналы. Сигналы: `response_received(text)`, `quest_received(quest_id)`, `reward_received(reward_id)`, `request_failed(error)`. Экспортируемое поле `base_url` по умолчанию указывает на `http://localhost:8000`.

Запрос: `POST {base_url}/chat` с телом `{ "message": ..., "configuration": { "state", "prompts", "quests", "rewards" }, "context"?: ..., "state_change"?: ... }`; ответ: `text`, `context`, необязательные `quest` и `reward`. Сервера в этом репозитории нет: нужен отдельный бэкенд ("Open LLM-NPC", по умолчанию `localhost:8000`); ссылка на него в README не дана.

## 4. Результаты и выводы автора

Своих выводов автор в репозиториях не пишет (только README-шаблон). Ниже выводы по каждой части на основании кода: что демонстрирует часть и на что обратить внимание.

### part1 (README: 1-я часть): основа
- Содержимое: игрок, два уровня, тайлмап, факел, переход между уровнями.
- `player.gd` (62 строки скриптов всего): `CharacterBody2D`, скорость 50, `Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")` (стандартные экшены Godot, WASD/стрелки), анимации `walk` / `default`, `flip_h` по знаку `x`. Комментарий в коде объясняет, что в Godot 4 эти экшены уже есть по умолчанию.
- `change_level.gd`: `Area2D`-триггер, `@export_file("*.tscn") var target_level`, затемнение через `ColorRect` и `Tween` (0.5 с туда, 0.5 с обратно), `change_scene_to_file`.
- Вывод: самый короткий путь "от нуля до ходьбы по уровню"; нет ни автозагрузок, ни ресурсов.

### part2 (2-я часть): квесты
- Добавлены: `GM` (автозагрузка), `QuestResource`, `QuestGoalResource` (`key`, `title`, `required`), `QuestProgress`, HUD квеста, панель квеста, `npc.gd` (состояния выдачи/сдачи квеста: `get_state`, `accept_quest`, `turn_in`, маркер `QuestMarker` с твином), предметы `item.tscn`/`bone.tscn`, эффект подбора `pickup_fx`.
- `GM.report_event(event_key, amount)`: универсальный вход для прогресса цели по ключу. Хорошая точка расширения.
- Вывод: квесты как данные в Resource + один менеджер событий; сцена не знает о логике квеста.

### part3 (5-я часть): бой и риск
- Добавлены: `Hitbox`/`Hurtbox` (сцены и скрипты: Hitbox делает `area.take_damage(u_damage, get_parent())`, Hurtbox эмитит `damaged(amount, attacker)`), `enemy.gd` (`move_speed 50`, `attack_distance 18`, `attack_cooldown 1.5`, `hp 30`, зона обнаружения, возврат домой, нокбэк с затуханием), `trap.gd`, `health_bar`, `attack_visual`, `death_effect`, автозагрузка `Effects` (спавн частиц смерти с самоудалением по таймеру 2 с), `game_over_ui`. В `GM`: `max_hearts`, `max_hp`, `lives` в "половинках сердец", сигналы `lives_changed`, `hp_changed`, `game_over`.
- Вывод: боевая система на сигналах между Area2D, без жёсткой связи игрока с врагом. Единый интерфейс `take_damage` на Hurtbox позволяет бить и игрока, и врагов, и ловушки.

### part4 (6-я часть): звук
- Добавлены: автозагрузка `AudioManager` (проигрыватель музыки с зацикливанием, пул из `MAX_SFX_PLAYERS = 8` плееров для SFX, защита от спама шагов `FOOTSTEP_INTERVAL 0.3`), аудио: `assets/audio/music/dungeon_ambient.mp3` и 10 `sfx/*.mp3` (footstep, death, enemy_attack, enemy_damage, level_transition, quest_complete, trap_activate, pickup, player_attack, player_damage).
- Diff против part3 минимален: в `trap.gd` одна строка `AudioManager.play_sfx("trap_activate", -3.0)`, в `quest_item.gd` `AudioManager.play_sfx("pickup")` и правки `enemy.gd`/`npc.gd`/`player.gd`: звук подключён точечными вызовами.
- Вывод: звук подключается без перестройки сцен благодаря автозагрузке, остальной код лишь вызывает `play_sfx`.

### part5 (7-я часть): LLM-NPC
- Добавлены: `OpenLlmNpc.gd` (класс-клиент), `NpcContextStore` (автозагрузка: словарь `npc_id -> context`, копирование при чтении и записи), `class_name NPCQuestGiver2D` убран из `npc.gd`, `next_quest` заменён; из `scenes` убран `quest_panel.tscn` и `quest_panel.gd` (панель заменена чатом).
- NPC теперь: нажатие `ui_select` рядом - чат (`PanelContainer`, `RichTextLabel`, `LineEdit`, кнопка "Отправить"), пауза игры на время диалога (`get_tree().paused = true`), метка "думает", сообщение об ошибке "Не могу сейчас ответить...". Квест выдаётся автоматически при первом сообщении (`_has_quest_to_offer`), завершение приходит от LLM как `reward` и идёт через `GM.on_llm_reward_received(reward_id)`.
- Контекст разговора сохраняется в `NpcContextStore` при `_exit_tree` и после каждого ответа, чтобы переживать смену сцен.
- Важный принцип в коде: "ВАЖНО: завершение делаем через GameManager" - LLM только сообщает `reward_id`, а решение о завершении принимает игровая логика (и только если NPC связан с активным квестом). LLM не управляет состоянием игры напрямую.
- Вывод: игра остаётся играбельной без LLM (при ошибке запроса показывается строка, квест можно закончить по `state_change`).

## 5. Ассеты

Одинаковый набор графики во всех пяти репозиториях (183 PNG, у part4-5 дополнительно аудио):

- `assets/graphics/Dungeon_Tileset.png`, `Dungeon_Tileset_at.png`, `Dungeon_Character_at.png`, `Dungeon_gif.gif`.
- `assets/graphics/character and tileset/`: `Dungeon_Character.png`, `Dungeon_Character_2.png`, `Dungeon_Tileset.png`, `demonstration.png`.
- `assets/graphics/Character_animation/`: `monsters_idle` (skeleton1, skeleton2, skull и др., варианты v1/v2 по 4 кадра в отдельных PNG) и `priests_idle`.
- `assets/graphics/items and trap_animation/`: arrow, box_1, box_2, chest, coin, flag, flamethrower, flasks, keys и др.
- `assets/graphics/interface/`: 49 файлов вместе с `.import` (стрелки `arrow_*`, рамки `square_*`).
- Аудио (part4-5): 1 mp3-музыка и 10 mp3-эффектов в `assets/audio/`.

Откуда взяты ассеты, кто автор, лицензия, чем сгенерированы (ИИ или покупной набор): в репозиториях не указано. Названия и структура (`Dungeon_Tileset`, `demonstration.png`) похожи на готовый платный/бесплатный пиксель-арт набор, но это догадка, проверить нечем. Файлы `.import` и `.uid` в клонах есть, `.godot/` в `.gitignore`.

## 6. Что можно позаимствовать (Unity, Pom Quest)

1. Накопительные снимки проекта по частям (по репозиторию на часть): ученик сверяет своё состояние с эталоном, а для ИИ это готовые чекпойнты и диффы "до/после" для объяснения шагов.
2. Квесты как данные: `QuestResource` + `QuestGoalResource` (ключ цели, название, сколько нужно) + `report_event(key, amount)`. В Unity - ScriptableObject для квеста и один `QuestManager.Report(key, n)`.
3. Hitbox/Hurtbox как отдельные компоненты с единым `take_damage(amount, attacker)` и сигналом `damaged`. В Unity - пара триггер-коллайдеров и интерфейс `IDamageable`.
4. Автозагрузки как сервисы (`GM`, `Effects`, `AudioManager`): в Unity - сервис-локатор/статический менеджер или ScriptableObject-канал.
5. Аудио-менеджер с пулом плееров SFX и защитой от спама шагов (cooldown 0.3 с): готовый шаблон и для Pom Quest.
6. Fade-переход между уровнями (`ColorRect` + `Tween`, 0.5 с туда и обратно) как минимальная реализация перехода между сценами.
7. Сердца в "половинках" (`lives` = 0..max_hearts*2) синхронизированы с HP: простая схема для Pom Quest, если нужны сердца и числовое HP одновременно.
8. LLM-NPC (part5): паттерн "LLM говорит, игровая логика решает". Состояние (`state`) выбирает системный промпт, квест и награда приходят как идентификаторы (`quest`, `reward`), игра обязана проверить их сама. Для диалогов спутников/NPC в Pom Quest: контекст хранится отдельно (`NpcContextStore`), игра работает и без LLM, ошибка не ломает игру.
9. Тон текстов квестов (юмор, лаконичные реплики "1-2 предложения") как образец для коротких системных промптов NPC.
10. Дисциплина инкремента: в part4 звук подключён точечными вызовами по одной строке в нескольких скриптах: добавляй сквозную функцию через автозагрузку, а не переписывай сцены.
