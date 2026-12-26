# Техническая архитектура GOVERNOR: ZERO HOUR
## 1. Технологии и воспроизводимость
Unity 6 LTS: сначала определить фактически установленный редактор и точный patch, сохранить ProjectVersion.txt; не менять версию без согласования. Universal 2D/URP 2D или обычный 2D шаблон, если проект уже существует. C#, Input System при наличии совместимого пакета, Tilemap, ортографическая камера, Pixel Perfect Camera при совместимости, uGUI + TextMeshPro (проверить кириллицу) либо существующий UI-стек проекта. Unity Test Framework. Все зависимости закрепить manifest.json и packages-lock.json; не добавлять дорогие/непроверенные пакеты. Для новых проектов — Git, стандартный Unity .gitignore (Library, Temp, Logs, Obj, Builds, пользовательские настройки, секреты); сохранять .meta, ProjectSettings и Packages. Не представлять проект как открывавшийся в Unity, если доступна только проверка файлов.

## 2. Структура репозитория
```text
Governor/
  AGENTS.md
  README.md
  Docs/
    01_GDD.md
    02_ARCHITECTURE.md
    03_ROADMAP.md
    04_MASTER_PROMPT.md
    05_START_0.1.md
    STATUS.md
    DECISIONS.md
    ASSET_LICENSES.md
  Assets/Governor/
    Core/               (контракты, ID, часы, случайность)
    Simulation/         (чистые C# правила и состояния)
      People/
      Politics/
      Economy/
      Regions/
      Crisis/
    Application/        (команды, запросы, сценарии)
    Infrastructure/     (сохранения, ИИ-адаптеры, загрузка данных)
    Presentation/
      World/            (движение, камера, интеракции, сцены)
      UI/               (HUD, меню, панели, ViewModels)
    Content/
      Art/ Sprites/ Tiles/ Portraits/
      Audio/
      Data/             (каталоги, сценарии, локализация)
      Prefabs/
      Scenes/
    Editor/             (генератор сцен и валидаторы)
    Tests/EditMode/
    Tests/PlayMode/
  Packages/
  ProjectSettings/
```
Каждая папка создаётся по необходимости; не плодить пустые классы. Assembly Definitions: Governor.Core, Governor.Simulation, Governor.Application, Governor.Infrastructure, Governor.Presentation, Governor.Editor и тестовые assemblies. Зависимости направлены внутрь: Simulation → Core, Application → Simulation/Core, Infrastructure → Application/Core, Presentation → Application/Core; композиция в Bootstrap. Чистые правила не зависят от MonoBehaviour, сцен, UI, внешнего ИИ или UnityEngine, кроме явно обоснованного адаптера. Запрет циклических ссылок. Состояние мира не дублировать в UI.

## 3. Модель состояния
- EntityId: стабильный строковый ID; не индекс массива, не имя объекта Unity. Catalogue IDs отделены от runtime IDs.
- WorldState: schemaVersion, scenarioId, rootSeed, randomStreamStates, calendar, playerId, activeLocation, actors, institutions, regions, economy, crisis, pendingEvents, tasks, documents, eventLog.
- ActorState: roleId, partyId, traits, skills, needs, money, familyIds, relationships, schedule, knowledge, memory, location, careerHistory.
- RegionState: population cohorts, budget ledger, stocks, production, service capacity, projects, leadership, trust, migration flows, diplomacy links, status.
- CrisisState: private parameters, phase, local exposure aggregates, reports, scheduled triggers, consequences. Отдельный публичный CrisisView, исключающий seed и скрытые поля.
- Document/Task: ID, createdAt, issuer, assignee, deadline, state, costs, approvals, effect reference.
- Definitions (ScriptableObject либо импортируемый JSON) неизменяемы при игре; сохраняются только IDs и изменяемые состояния. Все ID, диапазоны, ссылки и единицы валидируются при импорте.
- Инварианты: деньги в long, ресурсы в известных единицах, показатели 0–100, валидные ссылки, непротиворечивые балансы потоков. Операции в логических транзакциях, независимые от UI.

## 4. Команды, события, тик
UI → command → проверка условий/ролей/ресурсов → применение к WorldState → типизированные domain events → обновление read models → UI. Примеры: SubmitDocument, ApproveDocument, RequestRegionalAid, AdvanceTime, EnterLocation, SelectDialogueChoice. Результат содержит статус, код причины, user-facing message и ID событий. Запрещены прямые изменения чисел из UI.
Порядок одного игрового часа: запланированные события → NPC и потребности → производство/потоки → население/услуги → кризис → политические последствия → сводка. Ежедневные и месячные задачи запускаются строго один раз на граничном тике. Отдельные PRNG-потоки (crisis, npc, elections, world) с сериализуемым состоянием; детерминированная сортировка по ID, не использовать Unity Random для доменной логики. Сетевые ответы не изменяют детерминизм без записи утверждённого намерения. События имеют correlationId и последовательность.
Clock: один источник gameMinute, accumulator, max ticks per frame, state-based pause tokens для модалок; скорости 0/1/2/5/10. Движение использует deltaTime, Rigidbody2D или CharacterController-подобный адаптер. При ускорении не ускорять ходьбу/анимации неконтролируемо. Высокую скорость ограничивать бюджетом кадров, не терять тики.

## 5. Многоуровневая симуляция
L0 — активная локация: физика, анимация, персонажи; L1 — активный район/регион: агрегаты и важные NPC по часам; L2 — остальные регионы: раз в день; L3 — глобальная политика и экономика: раз в неделю/месяц, плюс важные события. При переходе уровней агрегаты сохраняются, представительные NPC материализуются на основании стабильных ID; не пересчитывать историю дважды. NPC планировщик использует ограниченные наборы возможных действий, расписания и utility score, фиксированные бюджеты вычислений. Проекты, торговые поставки, документы и сообщения используют очереди с датой исполнения.

## 6. Сцены и UI
Bootstrap: composition root, загрузка каталога, сессия; MainMenu; ElectionPrologue (с 0.3); GovernorOffice; AdministrationCorridor; Home; последующие сцены из каталога LocationDefinition. SceneTransitionService передаёт spawnId и сохраняет состояние, сервисы живут на уровне сессии, не создавать второй Bootstrap при загрузке. Scene lifecycle: suspend → fade → load → bind → spawn → resume.
В 0.1 создать кабинет, коридор, и простую вторую локацию (дом) с коллизией и точками E, не реальную карту здания. Тестовые ресурсы оригинальные и явно временные. Камера сглажена, сохраняет границы карты, не вращается. InputRouter блокирует перемещение при открытых модальных окнах. UI доступен при 1280×720 и 1920×1080.
Офлайн-диалоги: DialogueGraph (nodes, choices, requirements, effects). При появлении генеративного ИИ использовать ID известных NPC и официально доступных им фактов, структурированные предложения, ограничения длины. IConversationProvider с OfflineConversationProvider и optional remote adapter. Ключи только через окружение/защищённый локальный backend; никогда в Git, сохранении, логах или Unity build. Таймаут, cancellation, rate limit, cache, согласие, возврат к офлайн-режиму; не посылать реальные личные данные.

## 7. Сохранения и данные
Версионированный DTO (сериализация списков и родственных ID, не Unity references/dictionaries без адаптера). Файл в Application.persistentDataPath, временный файл → валидация → атомарная замена или безопасный эквивалент → резервная копия. Слоты, timestamp, версия схемы, дата внутри игры, контрольная сумма при необходимости, autosave после смены дня и перед важными событиями. Corrupt save: понятное сообщение, восстановление backup, не стирать повреждённый файл. Миграции шагами n→n+1; неизвестную более новую схему отклонить. Сохранять скрытый сценарий, состояния PRNG, флаги совещания, очередь событий, позицию и spawnId. После загрузки не разыгрывать повторно исполненные события.
Документы и моды — каталог декларативных данных, schemaVersion, безопасные ограничения размера/ссылок; никакого исполнения произвольного кода из JSON, запрещены path traversal и неизвестные команды. Источники и лицензии вести отдельными файлами.

## 8. Проверки и инструменты
Editor-генератор: меню Governor/Setup Prototype, идемпотентен, создаёт/обновляет только управляемые им ресурсы, не перезаписывает пользовательские сцены без подтверждения, регистрирует Build Settings. После повторного запуска нет дублей. Editor validator: обязательные сцены, spawnId, ссылки prefab, слои коллизий, кириллица, данные, отсутствие missing scripts. Генератор и тесты не входят в runtime.
EditMode: clock, pause stacking, event queue, seed, command validation, money conservation, save roundtrip, migration, data validation. PlayMode: меню, передвижение, камера, модальное окно, NPC и переход сцены, сохранение/загрузка. Batchmode только при фактически доступном редакторе и лицензии:
```powershell
& $UnityExe -batchmode -nographics -projectPath $Project -runTests -testPlatform EditMode -testResults $EditResults -logFile $EditLog
& $UnityExe -batchmode -nographics -projectPath $Project -runTests -testPlatform PlayMode -testResults $PlayResults -logFile $PlayLog
```
Перед запуском проверить CLI для установленной версии; не добавлять -quit к -runTests без проверки. Не считать exit code 0 достаточным: проверить XML и ошибки логов. Windows build — через фактически созданный и проверенный Editor-метод BuildWin64, если доступен модуль. Если отсутствует Unity, дать перечень ручных шагов и статус NOT RUN.
Цели производительности (проверить на заранее зафиксированном ПК, не обещать до измерения): 60 FPS при 1080p в 0.1, без ощутимых зависаний при тиках и сохранениях, 10 минут игрового теста без исключений. Позднее нагрузочные тесты ~1000 агрегатов, бюджет NPC/тик, профилировать до внедрения DOTS/Jobs. Логи с уровнем и времени, без секретов. Релизный HUD скрывает debug-панель и внутренние параметры.
