# shooter-claude-gpt-gemini

Репозиторий: https://github.com/studioigor/shooter-claude-gpt-gemini
Онлайн: https://studioigor.github.io/shooter-claude-gpt-gemini/
Видео: https://youtu.be/DLqXprOOvj8
Источник: клон `scratchpad/src/shooter-claude-gpt-gemini` (README и код; 1 коммит `837c99a` 2026-03-26, "Merge pull request #2 from MelomanMd/main", то есть в проект уже прислали PR со стороны).

Пересказ своими словами; оригинал — по ссылке выше; права на исходные материалы принадлежат автору репозитория.

## 1. Что это и зачем

"Эта игра — результат эксперимента, в котором три нейросети (Claude, GPT, Gemini) создавали 3D-шутер с нуля." Один общий шутер, к которому приложили руки все три модели, а не сравнение трёх отдельных игр. Это отличается от репозиториев со сравнениями (там у каждой модели своя папка).

README после заголовка состоит из двух разделов. «Технологии»: TypeScript + Vite, процедурная генерация графики (спрайты и текстуры рисуются кодом), raycasting-рендер. «Запуск»: онлайн-версия по ссылке выше; локально `npm install` и `npm run dev`; для Electron — `npm run electron:dev` и `npm run electron:start` (сборка рендерера и запуск локального desktop build).

Текстов заданий, промптов, описания вклада каждой модели, критериев и выводов в репозитории нет: только код. Всё про распределение работы между моделями - в видео (не просмотрено).

## 2. Подход и процесс

Из файлов видно:

- `package.json`: имя `shadow-corridors-overhaul`, версия 0.1.0, скрипты `dev`, `build` (`tsc -b && vite build`), `build:electron`, `electron:dev`, `electron:start`, `test` (`vitest run`). Зависимости: `phaser ^3.80.1`; dev: `electron ^35`, `typescript`, `vite ^6`, `vitest ^3`.
- Расхождение: README говорит про Raycasting-рендер, а в `package.json` Phaser. Возможно, Phaser используется как оболочка (сцена, ввод, текстуры), а рендер стен - собственный raycasting. Код `GameScene.ts` на 3325 строк не читал полностью.
- В корне лежит `legacy-single-file.html` (3801 строка): предыдущая версия, игра в одном файле. Название проекта "overhaul" говорит о переработке этого файла в TypeScript-проект.
- Структура `src/game/`: `core/` (config, math, runtime, types, validators), `data/` (weapons, enemies, levels), `render/` (generatedSprites.ts, 1629 строк, generatedTextures.ts, 1302 строки), `audio/` (MusicManager, SoundManager), `save/storage.ts`, `scenes/GameScene.ts` (3325 строк), `ui/GameUI.ts` (468 строк).
- Тесты (`tests/`): `content.test.ts` (проверка всех уровней через `validateLevelDefinition` и что кампания из 4 актов), `math.test.ts`, `storage.test.ts`, `weapons.test.ts`. Это единственный репозиторий группы, где есть автоматические тесты.
- Данные отделены от логики: оружие, враги, уровни - в `data/*.ts`, плюс валидатор уровня.
- Деплой: `docs/` (собранный сайт) для GitHub Pages; Electron-сборка для десктопа.
- `.idea/` закоммичена (IDE JetBrains).

## 3. Промпты и задания

Промптов нет. Единственное, что можно привести как "задание" - структура данных, которая отражает дизайн-документ.

Кампания (`tests/content.test.ts`): тест проверяет, что в `LEVELS` ровно 4 уровня и что заголовки актов идут по порядку: Act I "Breach Protocol", Act II "Industrial Escalation", Act III "Security Lockdown", Act IV "Reactor Core".

Цели уровня заданы данными (`data/levels.ts`, акт I `breach-protocol`, карта "Research Annex"): четыре записи с полями `id`, `label`, `description`, `type`. По порядку: дойти до атриума (`reach`), зачистить атриум (`clear`, привязка к `targetId` атриума), добраться до грузового лифта (`reach`), эвакуироваться на отмеченной площадке (`reach`).

Акт II называется `industrial-escalation` ("Smelting Array"), цели: "Cut the feed", "Hold the foundry core". Типы целей: `reach`, `clear`. Есть события-ловушки (`a1-atrium-lock`, `a1-depot-ambush`), хелперы создания врагов/бочек/генераторов/пикапов/пропсов.

Враги (`data/enemies.ts`): `Trooper`, `Stalker`, `Sentry Drone`, `Bruiser`, `Overseer`.

Оружие (`data/weapons.ts`), параметры по видам:

- Sidearm: точный запасной пистолет и добивание; урон 28, интервал 260, магазин 14, запас 120.
- Breacher: дробовик для ближнего боя; урон 15 x 8 дробин, интервал 600, магазин 6, запас 44.
- Pulse Rifle: постоянное давление; урон 17, интервал 95, магазин 42, запас 240.
- Plasma Caster: четвёртое оружие, параметры см. `data/weapons.ts`.

У каждого оружия поля `recoil`, `shake`, `alertRadius` (радиус тревоги врагов), `knockback`, `projectile`: дизайн-слой "ощущения" отделён от логики.

## 4. Результаты и выводы автора

Выводов в репозитории нет (они в видео). Из кода и структуры:

- Результат - не демо, а кампания из 4 актов с оружием (минимум 4 вида), 5 типами врагов, пикапами, бочками, генераторами, сохранением (`save/storage.ts`, с тестами), музыкой и звуком, UI, десктоп-упаковкой в Electron.
- Около 8 400 строк TypeScript в `src/game` и `tests` (сумма `wc -l`, 12 226 вместе с `legacy-single-file.html`) - заметно крупнее остальных проектов группы (кроме `ashen-crown`).
- Проект принял внешний PR (MelomanMd), коммит слияния 2026-03-26.

Это единственное сравнение группы, где неизвестно, как делилась работа между Claude, GPT и Gemini: README лишь пишет "три нейросети ... создавали 3D-шутер с нуля".

## 5. Ассеты

По README: "Процедурная генерация графики (спрайты, текстуры — всё рисуется кодом)". В коде: `render/generatedSprites.ts` (1629 строк) и `render/generatedTextures.ts` (1302 строки; value-noise `noise2d` на `hash2d`, `fbm` с ограничением октав до 2 "for startup performance", текстуры 128 px, `TEX_SIZE`; цвета пишутся как ABGR через `rgbToABGR`). Звук - `SoundManager.ts` и `MusicManager.ts`; внешних аудиофайлов в клоне нет (синтез в коде, не проверял детально). Внешних картинок/моделей нет; только `docs/` с собранным сайтом.

## 6. Что можно позаимствовать (Unity, Pom Quest)

1. Дизайн оружия/врагов как данные (`WEAPONS: Record<WeaponKey, WeaponDef>`) с полями "роль", `recoil`, `shake`, `knockback`: прямой аналог ScriptableObject-определений в Unity.
2. Валидатор данных уровня (`validators.ts`) + тест "каждый уровень проходит валидацию" + тест "в кампании ровно 4 акта": дешёвая защита от поломок контента, который пишет ИИ.
3. Цели уровня как данные с `type: 'reach' | 'clear'`, `targetId` и события-триггеры (`lock-in`, `ambush`) вместо скриптов в сцене. Для эпизодов Pom Quest.
4. Хелперы создания сущностей уровня (`enemy(id, archetype, x, y, encounterTag)`, `pickup`, `barrel`, `generator`, `prop`) для компактного описания уровней.
5. Разделение: `core/` (типы, математика, конфиг), `data/` (контент), `render/` (генерация текстур), `audio/`, `save/`, `ui/`, `scenes/`: чёткие границы для большого кода от ИИ. Минус: `GameScene.ts` вырос до 3325 строк, ИИ любят складывать всё в одну сцену.
6. Процедурные текстуры/спрайты как способ получить рабочий арт без художника (идея для прототипов и заглушек).
7. Сохранение с тестами (`storage.test.ts`, 90 строк): проверять сейв отдельно от игры.
8. Electron-упаковка и деплой на Pages: путь для быстрого показа билда (в Unity - WebGL-билд на Pages/itch).
9. Правило "legacy-single-file.html рядом": исходный монолит оставляют как эталон поведения при переписывании.
