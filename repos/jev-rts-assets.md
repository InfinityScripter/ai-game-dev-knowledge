# jev-rts-assets

Ссылка: https://github.com/studioigor/jev-rts-assets
Игра, которая его использует: https://github.com/studioigor/jev-rts (`jev-rts.md`). Один коммит «Initial release: JEV RTS Assets», 2026-09-20.

Как читал: клон частичный и пустой (без чекаута), поэтому структуру взял через `gh api repos/studioigor/jev-rts-assets/git/trees/HEAD?recursive=1` (2284 записи, не обрезано), README, `package.json` и `THIRD_PARTY_NOTICES.md` — из git-объектов. Тяжёлые файлы (текстуры, модели, `.blend`) не скачивал и не открывал; всё про их содержимое — по именам и размерам.

Пересказ своими словами; оригинал — по ссылке выше; права на исходные материалы принадлежат автору репозитория.

## 1. Что это и зачем

**Весь визуальный мир JEV RTS в виде UPM-пакета для Unity** `com.studioigor.jev-rts-assets` v1.0.0 (displayName «JEV RTS Assets», Unity 6000.6, зависимости URP 17.6.0 и uGUI 2.6.0). Мир: по одну сторону реки поселение людей, хвойный лес, тёплый огонь; по другую некрополь, мёртвые деревья, холодное свечение нежити; между ними мосты, рудники, руины, дороги. Пакет заменяет ранний `JevEnvironment.unitypackage`. Лицензия **не назначена** («общая лицензия, перекрывающая их условия, не назначена»): права на содержимое не прояснены, использовать как чужой контент.

Размер: ~1,55 ГБ (без `.meta`): `Runtime` ~0,65 ГБ (текстуры 466 МБ, модели 63 МБ, UI 39 МБ), `Source~` ~0,9 ГБ (исходные текстуры зданий 375 МБ, Blender-файлы, GLB). Файлов типа: 466 png, 166 mat, 157 fbx, 122 prefab, 84 blend, 35 glb, 27 asset, 22 shader.

## 2. Подход и процесс

Источники: `README.md`, `THIRD_PARTY_NOTICES.md`, `package.json`, дерево файлов, `Editor/JevAssetsSetup.cs` (имя).

- **Пайплайн происхождения** (из `THIRD_PARTY_NOTICES.md`): исходные модели **созданы с помощью Tripo** (3D-генератор), затем обработаны вручную: риг, материалы, сцены в **Blender (5.2)** и Unity; движения персонажей — **Mixamo**, адаптированы под модели проекта. В репозиторий включены только готовые анимации персонажей; библиотека скачанных Mixamo FBX/ZIP не распространяется. Этот ряд совпадает со слайдом `studioigor-pipeline`: «сложное — в Tripo/Meshy, затем Blender».
- **Сборка мира**: уровень `JevRts` разбит на префабы: `Landscape_A1..D4` (сетка 4x4 = 16 кусков ландшафта по 0,2–1 МБ), `Locations` (HumanBase, UndeadBase, GoldQuarry, Lumbercamp, ForestWatch, OldBridge, EastBridge, OldGraveyard, AbandonedAbbey, CrystalRavine), `TerrainAndRiver`, `LivingAtmosphere`, `PlanningMarkers`. Единая сцена `Runtime/Scenes` (1 файл) открывается командой **Tools → JEV RTS Assets → Open Environment Level**.
- **Редакторные утилиты** (`Editor/JevAssetsSetup.cs`): `Open Environment Level`, `Apply Environment Rendering` (назначает профиль в Graphics Settings и текущий Quality, Linear color space, BatchRendererGroup Variants -> Keep All; меняет настройки проекта только по явному вызову), `Validate Package Dependencies` (независимость от ассетов проекта и отсутствие потерянных скриптов в префабах). Есть `LivingLitShaderGUI.cs`.
- **Рендер-профиль**: Forward+, SRP Batcher, GPU Resident Drawer, GPU occlusion, Depth и Opaque Texture, 4 каскада теней, дистанция теней 140 м; постобработка включена; renderer feature тумана войны остаётся в игре.
- **Живой мир**: шейдер `LivingLit` (модифицированный URP Lit: ветер, покачивание растительности, ткань; файлы `LivingAnimation.hlsl`, `LivingLit*Pass.hlsl`, GBuffer, DepthNormals, motion vectors), `RiverWater.shader` (вода с глубиной сцены), `RainStreak.shader`, `Gameplay/FogOfWar.shader`; скрипты `WorldWind` (один на сцену), `WorldWeather` (дождь + процедурный звук дождя, префаб `Prefabs/Environment/Weather/WorldWeather.prefab`, нужна камера с тегом MainCamera), `LightFlicker`; VFX-префабы `Campfire`, `ColdSoulFire`, `DriftingDust`, `LowGroundMist`, `SoulEyeWisp`, `TorchFire`, `StaticMistCard`.
- **Проверка пакета**: отдельный импорт в пустой проект: 157 моделей, 30 анимационных клипов, без потерянных скриптов и ошибок шейдеров; все 84 `.blend` повторно открыты с проверкой ссылок на текстуры.
- Подход к исходникам: `Source~` (тильда в имени — UPM не импортирует папку в Unity) хранит редактируемые `.blend`, исходные и анимированные GLB, мастер-текстуры. Пути текстур Blender относительные и могут ссылаться на `Runtime`, поэтому перемещать репозиторий нужно целиком.
- Совместимость: сохранены исходные Unity GUID, поэтому старый unitypackage и новый пакет нельзя ставить одновременно; импорт «Install package from disk» по `package.json`, не копировать в `Assets`.

## 3. Промпты

В репозитории **промптов нет** (ни для Tripo, ни для текстур, ни для Blender-скриптов); не сохранены и логи генерации. Следы генерации: `Source~/Textures/generated/` (`dead-earth-albedo-agent.png`, `dead-earth-albedo-root.png`, `forest-floor-albedo.png`, `rock-albedo.png`, ~3 МБ каждая; в имени `-agent` и `-root` намёк на правку агентом, но способ не описан), `Source~/Textures/building-originals/*` (альбедо 16–23 МБ + metallic + roughness + `unity-mask` на каждое из 10 зданий; у town-hall-human есть ещё `ao` и `height`), `Source~/Textures/variants` (81 файл, 35 МБ). Инструменты генерации текстур не указаны.

## 4. Ассеты

**Структура:**

```
com.studioigor.jev-rts-assets/
  package.json  README.md  THIRD_PARTY_NOTICES.md  Documentation~/preview.jpg
  Editor/        JevAssetsSetup.cs, LivingLitShaderGUI.cs, Jev.Assets.Editor.asmdef
  Runtime/
    Art/         Animations/Characters (6 .controller), Materials (164 .mat), Meshes, Models (171 файл, FBX),
                 Shaders/{Environment,Gameplay}, Textures (280 файлов, 466 МБ), UI/{Fonts,Portraits}
    Prefabs/     Buildings (12), Characters/{Human,Undead,Animated}, Environment (57), Levels/JevRts, VFX, Cameras (2), Lighting (3)
    Environment/ LightFlicker.cs, WorldWeather.cs, WorldWind.cs
    Scenes/      Settings/{Rendering,PostProcessing}  TextMesh Pro/
  Source~/       Blender/ (84 .blend), Models/{buildings,characters,equipment} (GLB), Textures/{Embedded,building-originals,generated,variants}
```

**Персонажи:** 2 фракции x 3 класса (рабочий, мечник, лучник) = 6 анимированных префабов; клипы Idle, Walk, Run, Attack, Death + Animator Controller на каждого; в `Source~/Models/characters`: по 3 GLB «статичных» (3–4 МБ) и 3 «animated» (6–15 МБ) на фракцию; риг-файлы Blender `archer-human.blend` (28 МБ), `archer-undead.blend` (43 МБ), `swordsman*-rigged.blend` (12–13 МБ), `worker*-rigged.blend` (12 МБ). Снаряжение: меч, щит, лук, колчан, стрела, молот (люди), кирка — GLB 2,3–3,4 МБ каждый, по фракциям.

**Здания:** ратуша, дом, казарма, стрельбище, сторожевая башня x 2 фракции (10 GLB по 8,5–10,5 МБ + 10 `.blend` по ~2 МБ) и два основания стройки (`construction-foundation-human/undead`). Мастер-текстуры зданий огромны (альбедо 16–23 МБ на здание).

**Окружение (Blender-исходники по папкам):** foliage (23: ели large/medium/small + LOD2, мёртвые деревья + LOD2, кусты, пни и грибы, павшее дерево), necropolis (7: bone-arch, dead-root-cluster, fissure-rock, grave-cluster, necropolis-obelisk, ritual-circle, ruined-crypt), rocks (7), ruins (5), fences (4), fire (5: brazier-iron, campfire, fire-bowl, lantern-hanging, torch-post), details (5: road-sign, rock-grass, rock-vines, supply-crates, timber-stack), mines (2: gold, crystal), structures (bridge-stone), terrain (scene-terrain, river-water), ground-cover (grass-tuft, pebble-patch). Общий `JevRts.blend` — 78 МБ.

**UI:** шрифты Roboto Regular/Medium (лицензия Roboto приложена), TMP-ассеты `HudRegular`/`HudSemibold` (25 и 13 МБ), портреты (PNG ~40–85 КБ) на все 6 юнитов, 10 зданий и 2 фракции (336 КБ), TextMesh Pro Essentials (Liberation Sans, шейдеры).

**Форматы:** FBX для Unity (157), GLB для исходников (35), PNG-текстуры (466, из них 280 в Runtime), `.blend` (Blender 5.2, 84 файла), `.mat`/`.prefab`/`.asset`, шейдеры HLSL и ShaderGraph (4).

**Лицензии и источники** (из `THIRD_PARTY_NOTICES.md`): модели Tripo (условия сервиса сохраняются), Mixamo-анимации (условия Adobe сохраняются), `LivingLit*` — модифицированный код Unity URP под Unity Companion License (уведомление в `LivingLit-ThirdParty.md`), Roboto — оригинальная лицензия, TextMesh Pro Essentials — оригинальные уведомления. Общей лицензии нет, и файл прямо говорит, что не даёт отдельной лицензии на контент.

## 5. Что можно позаимствовать (Unity, Pom Quest)

1. **Схема «Tripo -> Blender (риг, материалы) -> Mixamo -> Unity-префабы»** как путь для 3D-персонажей, если Pom Quest когда-нибудь пойдёт в 3D; для 2D-героя напрямую не нужна.
2. **Игра и ассеты отдельными репозиториями** через UPM `file:`-зависимость, исходники в `Source~` (не импортируются Unity), runtime в `Runtime/`.
3. **Валидатор пакета** (`Validate Package Dependencies`) и команда «Apply Environment Rendering», меняющая настройки проекта только по явному вызову: шаблон для безопасных редакторских инструментов.
4. **Шейдер «Living»** (ветер, ткань) на основе URP Lit с корректной интеграцией в GBuffer/DepthNormals/MotionVectors — идея для оживления травы и листвы; но лицензия Unity Companion License.
5. **Единые скрипты мира**: `WorldWind` (один на сцену), `LightFlicker`, `WorldWeather` — три маленьких компонента дают живую сцену.
6. **LOD2-варианты** деревьев как отдельные Blender-файлы и префабы с настроенным LODGroup; в Unity 6 + GPU Resident Drawer это дёшево по CPU.
7. **Разбиение уровня на сетку префабов ландшафта** (`Landscape_A1..D4`) и набор `Locations` — удобно для стриминга и командной правки сцены.
8. **Портреты юнитов/зданий** единым стилем для HUD-карточек.
9. **Раздел THIRD_PARTY_NOTICES с явным «общая лицензия не назначена»** — образец честной документации происхождения (важно и нам при публикации Pom Quest).
10. **Осторожность:** репозиторий без лицензии, и сгенерированные Tripo модели имеют собственные условия сервиса — копировать ассеты в Pom Quest нельзя без разрешения автора (channel.studio.igor@gmail.com указан в `package.json`).
