# База знаний: GitHub studioigor

Источник: https://github.com/studioigor (Studio Igor, 26 публичных репозиториев, с января 2026). Автор делает игры с помощью ИИ и снимает про это видео. Собрано 2026-11-08 из поверхностных клонов (без тяжёлых бинарников). Подробности по каждому репозиторию — в `repos/`.

**Лицензии.** У большинства репозиториев файла LICENSE нет, то есть по умолчанию все права у автора. `studioigor-pipeline` прямо помечен как proprietary. Поэтому в базе только пересказ своими словами, короткие термины и ссылки на оригиналы; права на исходные материалы принадлежат авторам.

## Карта репозиториев

| Группа | Репозиторий | Суть |
|---|---|---|
| Скиллы и процесс | [studioigor-skill](repos/studioigor-skill.md) | Главный скилл: 10 фаз от интервью до релиза, автопилот, gauntlet, 8 ролей агентов |
| | [game-exp-skills](repos/game-exp-skills.md) | `gauntlet-loop` и `gamemaker` для Claude Code и Codex |
| | [gamestudio](repos/gamestudio.md) | Студия ИИ-воркеров: пачки задач, веса, скрипты проверок |
| | [studioigor-pipeline](repos/studioigor-pipeline.md) | Презентация «Не делай игру. Настрой пайплайн.» (46 слайдов) |
| Арт и анимация | [ref2game](repos/ref2game.md) | Из референса в игру: библия стиля, критики, версии для Claude и Codex |
| | [3d-animator-skill](repos/3d-animator-skill.md) | 3D-анимация в Blender и Unity, числа по походке и реакциям |
| | [3d-to-2d](repos/3d-to-2d.md) | Браузерный конвертер 3D-модели в спрайт-лист (8 направлений) |
| | [lighthouse-uikit](repos/lighthouse-uikit.md) | UI-кит, структура 5 промптов ImageGen, скилл `reference-uikit` |
| Шаблоны и задания | [dust-horizon-template](repos/dust-horizon-template.md) | Производственный пакет: бриф и 9+ промптов по этапам |
| | [dungeon-crawler-template](repos/dungeon-crawler-template.md) | Задание для соревнования моделей на тайлсете 0x72 |
| | [game-plan-for-local-llm](repos/game-plan-for-local-llm.md) | План на 58 КБ для локальных моделей, этапы M0–M8 |
| | [random-game-prompt-generator](repos/random-game-prompt-generator.md) | 25 жанров, 49 стилей, 107 механик |
| Готовые игры | [dust-horizon](repos/dust-horizon.md) | Godot 4.6, две реализации одной игры |
| | [jev-rts](repos/jev-rts.md) | Unity 6 RTS, ИИ командует армией, 234 EditMode-теста |
| | [ashen-crown](repos/ashen-crown.md) | TypeScript RTS, 14 задач бэклога, контракт art-pipeline |
| | [shooter-claude-gpt-gemini](repos/shooter-claude-gpt-gemini.md) | Шутер на Phaser, Electron |
| | [godot-tutorials](repos/godot-tutorials.md) | 5 частей «Pixel Dungeon», в конце NPC на LLM |
| | [open-llm-npc](repos/open-llm-npc.md) | Сервер диалогов NPC и клиенты под движки |
| Сравнения моделей | [fable-51-vs-5](repos/fable-51-vs-5.md), [gpt56-fable5-blind-test](repos/gpt56-fable5-blind-test.md), [gpt54-gemini31pro-claude46](repos/gpt54-gemini31pro-claude46.md) | Одинаковые задания, слепой выбор A/B |

`jev-rts-assets` (графика RTS, около 1,2 ГБ) — см. файл `repos/jev-rts-assets.md`, если он есть в папке.

## Подход автора в одном абзаце

Цель не игра, а **пайплайн, который делает игры**. Человек принимает решения и делает вкусовую приёмку, агент делает остальное. Проверка в три уровня: скрипты, потом критики по кадрам, потом человек. Всё, что можно измерить, получает число и порог; слова без чисел («красиво», «плавно») запрещены.

## Сквозные приёмы

**Процесс**
- 10 фаз с воротами (`studioigor-skill`): интервью, механики, вертикальный срез до полировки, релиз. Стоп после 3 пивотов.
- На каждую механику свой «gym» (песочница) с живой панелью настройки.
- Автопилот по расписанию (CronCreate): решения за пользователя помечаются `--by proxy`.
- `gauntlet`: слепой A/B (скрипты `ab.py`, `reveal.py`), commit-then-reveal; ротация линз критиков; диск вместо контекста.
- Защитные индикаторы цикла: NO-OP STREAK, GATE QUARANTINE, STALL, ARCH CHECK DUE.
- Контракт объёма в числах: строки не удаляются, чтобы «улучшить» отчёт.
- `gamestudio`: задачи пачками по зонам, размеры XS–XL с весами 1/2/3/5/8, бюджет пачки 15–20, не больше одной XL и двух L. Каждое правило привязано к измерению (454 запуска на 50 задач → 22 карточки за 12 запусков).
- Один владелец факта; первая строка отчёта отвечает на заданный вопрос; проверка называется командой и кодом выхода.

**Задачи в бэклоге** (`ashen-crown`): единый шаблон «Коротко / Контекст / Предыдущие задачи / Что сделать / Implementation notes / Проверка / Что будет дальше».

**Паттерн для NPC** (`godot-tutorials`, `open-llm-npc`): LLM говорит, игровая логика решает. Квесты и награды выдаются один раз, ввод игрока оборачивается в `[PLAYER]…[/PLAYER]` и санитизируется.

## Промпты (где искать описание; тексты — в оригинальных репозиториях)

| Что | Где |
|---|---|
| Концепт-арт по сценам, object sheets, Blender-окружение | `dust-horizon-template.md` |
| Структура 5 ImageGen-промптов (ассет, фон, правка с `ABSOLUTE INVARIANTS`, снятие меток, мазок под 3-slice) | `lighthouse-uikit.md` |
| Каркас промпта, библия стиля, чеклист «как у выпущенной игры» | `ref2game.md` |
| Устройство тика автопилота | `studioigor-skill.md` |
| Задания FPS и RTS для сравнения моделей | `fable-51-vs-5.md` |
| Три задания блинд-теста (пираты, эволюция, свободная игра) | `gpt56-fable5-blind-test.md` |
| Системные промпты NPC | `open-llm-npc.md`, `godot-tutorials.md` |
| Генератор случайной идеи игры | `random-game-prompt-generator.md` |

## Скиллы, рулы и роли

- `studioigor-skill`: 8 шаблонов ролей (art-director, game-designer, gameplay-programmer, level-designer, narrative-designer, qa-tester, sound-designer и др.) с единым контрактом возврата.
- `game-exp-skills`: `gauntlet-loop`, `gamemaker` (лестница из 8 ступеней, 8 фасетов с планками, персоны критиков).
- `ref2game`: критик «похожести на референс», измеряемые проверки рига (скольжение стопы, хромота, «поп»).
- `lighthouse-uikit`: скилл `reference-uikit` и `audit_bundle.py`.
- `3d-animator-skill`: фаза шага от расстояния, трапеция скорости, десинхронизация групп, числа по телеграфам и хит-стопу, ловушки Animator.
- Версии для Claude Code и Codex ведутся параллельно (`claude/` и `codex/`); различаются в основном генератором картинок, конфигом, вопросами и критиками.

## Ассеты

- Стратегия «делать самому» в Blender-скриптах, палитровый атлас с фильтром Closest (`studioigor-skill`).
- Риги: Quaternius UAL, Mixamo; 3D из картинок: Tripo; экспорт `export_glb.py`, предпросмотр `preview.py`; бюджеты по платформам; реестр лицензий; захват кадров (`StudioCapture.cs` для Unity).
- 2D из GPT Image: листы на хромакее, нарезка по компонентам, west зеркалится из east, manifest с enabledKeys (`ashen-crown`, скрипт `process-art-assets.py`).
- UI: 3-slice (340/430 px), манифест вырезок.
- Спрайты 3D→2D: 8 азимутов в строках, кадры в столбцах, предупреждение о листе больше 16384 px (`3d-to-2d`).
- Готовые тайлсеты: 0x72 DungeonTileset II (`dungeon-crawler-template`); шрифты Golos Text, Oswald (OFL) в `dust-horizon`; см. `THIRD_PARTY.md` там же.

## Что взять в Pom Quest (Unity)

1. Вертикальный срез до полировки и числа вместо прилагательных в приёмке.
2. Библия стиля, вставляемая дословно в каждый вызов генератора, плюс правка «change only X».
3. Пороги по анимации из `3d-animator-skill` (шаг от расстояния, телеграфы, хит-стоп) для боёв шпица.
4. Нарезка листов на хромакее и manifest из `ashen-crown` для спрайтов.
5. `StudioCapture.cs` и критик по кадрам для проверки в Unity.
6. Шаблон задач бэклога и веса XS–XL для плана Pom Quest.
7. Слепой A/B и commit-then-reveal, когда надо выбрать из вариантов арта.

## Что не проверено

- Часть файлов помощники читали по разделам и докстрингам, не построчно (отмечено в шапках файлов): переводы README, `css/style.css`, клиенты Unreal и Godot в `open-llm-npc`, часть `lighthouse-uikit` (`app.js`, `preview.js`, `kit/*`), лицевые разделы `3d-animator-skill`.
- Расхождение: `session.gd` в `game-exp-skills` снимает кадры с `--headless`, а `capture.gd` в `studioigor-skill` пишет, что при `--headless` `get_image()` возвращает null. Не проверено на практике (и относится к Godot, не к Unity).
- Размеры кадров в задачах 001–003 `ashen-crown` (128 и 32) не совпадают с `art-pipeline.md` и скриптом (192 и 64); README там устарел.
- В сравнениях моделей авторских оценок в репозиториях почти нет: итоги в видео.

## Лицензия и права

Мои тексты (индекс, структура, выводы, раздел «Что взять в Pom Quest») — [CC BY-NC 4.0](LICENSE): можно использовать и пересказывать с указанием автора, коммерческое использование — только по договорённости.

Эта лицензия **не распространяется** на исходные материалы репозиториев github.com/studioigor: их права принадлежат автору, у `studioigor-pipeline` лицензия proprietary. Здесь пересказ своими словами и ссылки на оригиналы; тексты промптов и скиллов смотрите в самих репозиториях.
