# dust-horizon

Ссылка: https://github.com/studioigor/dust-horizon
Шаблон, по которому делалась игра: `dust-horizon-template.md` (тот же автор, то же видео https://youtu.be/o2Uno1xtfh8 по шаблону).

Пересказ своими словами; оригинал — по ссылке выше; права на исходные материалы принадлежат автору репозитория.

## 1. Что это и зачем

Готовый исходный код игры **«Пыльный горизонт / Dust Horizon»** на Godot 4.6.1: короткий кинематографичный first-person survival (выбраться из бункера, починить машину, пережить мутантов, уехать). Один коммит «Initial public source release», 2026-09-10. Лицензия **MIT, © 2026 studioigor** (только на материалы проекта; сторонние компоненты сохраняют свои лицензии).

В репозитории **две самостоятельные реализации одной игры**:

| Папка | Что это | Размер в рабочей копии | Файлов в git |
|---|---|---|---|
| `game-gpt` | компактная реализация с процедурным построением мира: 12 скриптов, 1 сцена | ~63 МБ | 128 GLB, 61 PNG, 12 gd, 10 gdshader, 1 tscn |
| `game-fable` | реализация с отдельными системами мира, боя, звука, интерфейса: 91 скрипт, 26 сцен, 84 ресурса `.tres` | ~545 МБ (из них аудио 153 МБ, текстуры 279 МБ) | 229 GLB, 172 PNG, 347 bin, 91 gd, 84 tres, 26 tscn, 8 gdshader |

Имена `game-gpt` и `game-fable` в README не расшифрованы. Это похоже на сравнение двух моделей (в канале студии есть видео-тесты GPT и Fable), но такого объяснения в репозитории нет, это только предположение. Всего в git 1901 файл; `.git` ~1,1 ГБ.

## 2. Подход и процесс

Источники: `README.md`, `THIRD_PARTY.md`, `build_web.py`, `project.godot` обеих игр, структура скриптов. Процесса разработки (промптов, логов) в репозитории **нет**: README прямо говорит «Рабочие материалы разработки, личные настройки, сохранения и история исходного рабочего каталога не входят в репозиторий».

Что видно по коду и структуре:

- **Следование шаблону.** Имена ассетов совпадают с `NAMING_CONVENTION.md` из шаблона (`Bunker_BlastDoor_Main.glb`, `Road_Straight_Damaged_A.glb`, `Rock_Medium_A.glb`, `BG_Pylon_A.glb`, `Vehicle_Escape_A.glb`, префиксы `Prop_`, `Int_`, `Arena_`, `Decal_`, `Garage_`, `GasStation_`). Набор из 14 environment-kits и 3 листов объектов воспроизведён в обоих проектах (blast door: `Frame`, `Gearbox`, `Main`, `Rails`; машины и пропсы; арена; декали). Интерактивные пропсы в `game-fable/assets/props`: `Int_AntennaBox_A`, `Int_Battery_A`, `Int_Breaker_A`, `Int_Flashlight_A`, `Int_FuelCan_A`, `Int_Fuse_A`, `Int_Generator_A`, `Int_HandCrank_A`, `Int_MeleeWeapon_A`, `Int_PowerCable_A`, `Int_Radio_A`, `Int_VoltMeter_A` — ровно 12 предметов листа №3.
- **Структура главы** в `game-fable/scripts/core/game.gd`: `CHAPTERS = [intro, bunker, blast_door, reveal, wasteland, station, repair, engine, escape, montage, credits]`; чекпоинты `bunker_start`, `chamber`, `exterior`, `station_arrival`, `engine_start`; три уровня-сцены `Bunker.tscn`, `Wasteland.tscn`, `GasStation.tscn`; предметы `items = {battery, fuel, ignition}`; `engine_pct`; `tension`; сохранение в `user://save.json`. Это прямое воплощение флоу из мастер-промпта шаблона.
- **Организация кода `game-fable`** по доменам: `scripts/{audio, combat, core, enemies, interact, player, render, ui, vehicle, world}`. Враги: `fast.gd`, `heavy.gd`, `stalker.gd`, `enemy_base.gd`, `enemy_director.gd`, `horde_silhouettes.gd` (иллюзия орды силуэтами), `spawn_point.gd`. Мир: `blast_door.gd`, `repair_loop.gd`, `engine_start.gd`, `escape_sequence.gd`, `scatter.gd`, `highway.gd`, `wasteland_cinematics.gd`, `level_*.gd`. Рендер: `atmosphere.gd`, `post_process.gd`, `lens_flare.gd`, `flicker.gd`, `fx.gd`. Автозагрузки в `project.godot`: `Events`, `Settings`, `Audio`, `Game`, `Cine`; разрешение 1920x1080 (в `game-gpt` 1280x720), главная сцена `res://scenes/Main.tscn`.
- **Организация `game-gpt`**: плоские скрипты `world_builder.gd`, `world_dressing.gd`, `game.gd`, `player.gd`, `enemy.gd`, `interface.gd`, `effects.gd`, `procedural_audio.gd`, `weather_atmosphere.gd`, `surface_finish.gd`, `cover_fragments.gd`, `menu_art.gd`; десять шейдеров: `desert_ground`, `dry_grass`, `filmic`, `ground_decal`, `heat_haze`, `road_wear`, `surface_weathering`, `viewmodel_finish`, `wasteland_sky`, `wind_dust_ribbon`. Мир строится кодом из GLB (`world_builder.gd`).
- **Рендер**: `gl_compatibility` и для desktop, и для web (комментарий в README: часть эффектов освещения ограничена этим рендером); Godot 4.6.1 Standard без .NET.
- **Звук полностью процедурный, без записанных файлов.** В `game-fable`: `scripts/audio/dsp.gd`, `sfx_lib.gd`, `sfx_recipes_a..d.gd`, `sfx_catalog.gd`, `music_recipes.gd`, `music_system.gd`, `ambience.gd`, `vehicle_engine_audio.gd`, `audio_renderer.gd`. `AudioRenderer` (VERSION 10, SEED 20260908, 48000 Гц) «запекает» SFX и музыку в бинарные `.bin` (347 штук, `assets/audio/baked/`, 153 МБ), чтобы не ждать синтеза при первом запуске (README: «заранее синтезированный звук: это сокращает ожидание при первом запуске»). Имена заготовок: `amb_*` (bunker_drone, wind_desert, crows, drip, radio_static…), `bd_*` (blast door: hydraulic_loop, lockarm_clank, door_slide_loop…), `car_*`, `barrel_*`, `breaker_*` и др. Нормализация: RMS петель -20 dB, музыки -18 dB, пик -1 dB. Музыка — рецепты на MIDI-нотах (тема, аккорды, пады). В `game-gpt` — свой `procedural_audio.gd`.
- **Веб-сборка для itch.io** (`build_web.py all`): экспорт Godot headless, свой загрузчик больших `.pck` (делит на части до 160 МБ, склеивает в памяти), восстановление Pointer Lock после выхода (`web/pointer-lock.js`), заставка «ПЫЛЬНЫЙ ГОРИЗОНТ Загрузка…», добавление лицензий в ZIP, проверка лимитов itch.io (до 1000 файлов, до 200 МБ на файл, до 500 МБ суммарно). Нужны Export Templates 4.6.1 и заголовки COOP/COEP (SharedArrayBuffer).
- Управление: WASD, мышь, E взаимодействие, ЛКМ выстрел, R перезарядка, Esc пауза; мобильного управления нет.

## 3. Промпты

В репозитории **нет** промптов, истории чатов и инструкций агенту (CLAUDE.md/AGENTS.md отсутствуют; `.gitignore` исключает `.claude/`, `.codex/` и т.п.). Промпты, по которым собиралась игра, — это материалы шаблона (`dust-horizon-template.md`): 9 концепт-промптов, 3 листа объектов, 14 Blender-промптов и мастер-ТЗ.

## 4. Ассеты

**Модели (GLB):** `game-gpt` 128 GLB, `game-fable` 229 GLB. Все файлы — glTF 2.0; в заголовке `asset` только `{"version":"2.0"}`, поле `generator` не заполнено, поэтому **чем именно сгенерированы/смоделированы модели, из репозитория установить нельзя**. Персонажи-существа в `game-gpt` (`FastCreature.glb`, `HeavyCreature.glb`) идут со скелетом (кости вида `Hand.L`, `Forearm.L`, `Finger1.L`) и текстурами `*_BaseColor.png`, `*_Metallic-*_Roughness.png`, `*_Normal.png`; в `game-fable` три существа: `Creature_Fast_A`, `Creature_Heavy_A`, `Creature_Stalker_A`.

Состав `game-fable/assets` (число файлов в git без .import/.uid): bunker 78 (модульные секции, `Assembly_BunkerCorridor/MachineryRoom/BlastDoorChamber.glb`, `Bunker_BD_*` — детали камеры гермодвери, `Bunker_BlastDoor_Main`, `Bunker_BlastDoorHydraulics_A`, `Bunker_Ceiling_*`, `Bunker_ControlTerminal_A` и т.д.), gas_station 46, wasteland 65, props 23, decals 36, creatures 3, vehicle 1, weapons 1, textures (surfaces 109, ground 15, decals 24). Материалы: 84 `.tres` + `scripts/dh_material_library.gd`; шейдеры: 8 `.gdshader`.

**Текстуры PBR:** наборы `albedo/normal/rough`, формат PNG. `textures/ground`: cracked_earth, dirt_red, gravel, rocky_soil, sand (ровно «tileable PBR ground materials» из промпта 05). `textures/surfaces`: asphalt, asphalt_faded, concrete_floor, concrete_light, concrete_wall и др. `textures/decals` 24 файла (в промпте 14: cracks, rust streaks, peeling paint, oil stains, mud, sand accumulation, tire marks, scorch marks, water stains, warning stripes, chipped metal, markings). В `game-gpt` текстуры в `environment/textures/` с 20-значными hex-именами (хеш-имена, типичные для экспорта).

**Шрифты:** `game-gpt/assets/fonts` — Oswald и Golos Text, обе под SIL OFL (тексты в `licenses/Oswald-OFL.txt`, `licenses/GolosText-OFL.txt`). В `game-fable` шрифтов-файлов нет (ttf 0), тема в `game-fable/theme`.

**Звук:** синтез в коде (см. раздел 2), записанных аудиофайлов (.ogg/.wav) в репозитории 0.

**Движок и библиотеки:** Godot Engine (MIT/Expat) и его встроенные библиотеки — `licenses/engine-and-libraries.txt` (Bullet, Jolt, Betsy и др.); бинарники движка не включены, добавляются из официальных export templates при сборке.

**Структура:**

```
dust-horizon/
  README.md  LICENSE(MIT)  THIRD_PARTY.md  build_web.py  .gitattributes  .gitignore
  licenses/ (engine-and-libraries.txt, Oswald-OFL.txt, GolosText-OFL.txt)
  web/pointer-lock.js
  game-gpt/   project.godot export_presets.cfg assets/{characters,environment,fonts,props,weapons} scenes/ scripts/ shaders/
  game-fable/ project.godot export_presets.cfg icon.svg assets/{audio/baked,bunker,creatures,decals,gas_station,props,textures,vehicle,wasteland,weapons} audio/ materials/ scenes/ scripts/ shaders/ theme/
```

`.gitattributes`: `* text=auto eol=lf`, бинарники (`*.png *.glb *.bin *.ttf *.ogg *.wav`) помечены `-text`.

## 5. Что можно позаимствовать (Unity, Pom Quest)

1. **Процедурный звук вместо записанных файлов** (DSP-рецепты с детерминированным seed, запекание в бинарники и манифест): подход применим в Unity через `AudioClip.SetData`, как уже сделано в `jev-rts` (`ProceduralAudio.cs`).
2. **Главы и чекпоинты как данные**: список `CHAPTERS`, словарь `CHECKPOINT_CHAPTER` и `CHECKPOINT_LEVEL`, сохранение одним JSON — простой каркас прохождения.
3. **Один «режиссёрский» слой на эпизод** (`wasteland_cinematics.gd`, `escape_sequence.gd`, `cine.gd`): катсцены отдельными скриптами, не вшитыми в геймплей.
4. **Иллюзия орды силуэтами** (`horde_silhouettes.gd`, `enemy_director.gd` со стадийным спавном) вместо большого числа реальных врагов — дёшево для 2D/Unity.
5. **Эскалация по проценту прогресса** (`engine_start.gd`, `tension`): единая переменная напряжения управляет звуком и спавном.
6. **Сборка веб-версии одним скриптом** с проверкой лимитов площадки (`build_web.py`): шаблон для автоматизации WebGL-сборки Unity на itch.io (кусочная загрузка больших файлов, восстановление Pointer Lock).
7. **Сравнение двух реализаций по одному ТЗ** в одном репозитории (`game-gpt` / `game-fable`): удобный способ A/B двух подходов или моделей.
8. **Единый каталог материалов** (`dh_material_library.gd`) и общий пост-процесс (`post_process.gd`, `atmosphere.gd`) для единого вида.
9. **MIT + THIRD_PARTY + licenses/** как образец оформления публикации с шрифтами OFL.
10. Для Pom Quest прямого визуального переиспользования нет (3D, first-person, Godot); ценность — процессная, остальное см. `dust-horizon-template.md`.
