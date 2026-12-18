[English](README.md) · [**Русский**](README.ru.md) · [Українська](README.uk.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/mirbi-banner-dark.svg">
  <img alt="Mirbi — независимая системная разработка" src="docs/assets/brand/mirbi-banner-light.svg" width="100%">
</picture>

Я — **Mirbi (Garyu-tt)**, независимый разработчик, системный архитектор и исследователь. Я основал перечисленные ниже проекты, определяю их концепции и архитектурное направление. Моя работа связывает низкоуровневое исполнение, компактные интерфейсы, распределённую инфраструктуру и долговременные исследования с участием ИИ.

Я хочу создавать системы с понятным распределением ответственности, проверяемым поведением и результатами, которые другой инженер сможет воспроизвести. У каждого проекта своя задача. Их интеграция развивается через явные контракты и документированные эксперименты.

[Каталог проектов](#каталог-проектов) · [Подтверждённые результаты](#подтверждённые-результаты) · [Философия разработки](#философия-разработки) · [Авторство](docs/CREDITS.md)

## Экосистема

Каждая векторная карточка — ссылка. Пунктир обозначает связь между проектами и не означает, что вся система уже развёрнута. **Доступ к репозиторию ExoUI пока ограничен.**

<table>
<tr><td width="47%"><a href="https://github.com/Garyu-tt/exoboot"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/exoboot-card-dark.svg"><img alt="exoboot — open project" src="docs/assets/brand/exoboot-card-light.svg" width="100%"></picture></a></td><td width="6%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/relationship-dark.svg"><img alt="Related projects" src="docs/assets/brand/relationship-light.svg" width="100%"></picture></td><td width="47%"><a href="https://github.com/Garyu-tt/skrillex"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/skrillex-card-dark.svg"><img alt="skrillex — open project" src="docs/assets/brand/skrillex-card-light.svg" width="100%"></picture></a></td></tr>
<tr><td width="47%"><a href="https://github.com/Garyu-tt/ExoUI"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/exoui-card-dark.svg"><img alt="ExoUI — репозиторий с ограниченным доступом" src="docs/assets/brand/exoui-card-light.svg" width="100%"></picture></a></td><td width="6%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/relationship-dark.svg"><img alt="Related projects" src="docs/assets/brand/relationship-light.svg" width="100%"></picture></td><td width="47%"><a href="https://github.com/Garyu-tt/EmergMesh"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/emergmesh-card-dark.svg"><img alt="EmergMesh — open project" src="docs/assets/brand/emergmesh-card-light.svg" width="100%"></picture></a></td></tr>
<tr><td width="47%"><a href="https://github.com/Garyu-tt/mikoshi"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/mikoshi-card-dark.svg"><img alt="mikoshi — open project" src="docs/assets/brand/mikoshi-card-light.svg" width="100%"></picture></a></td><td width="6%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/relationship-dark.svg"><img alt="Related projects" src="docs/assets/brand/relationship-light.svg" width="100%"></picture></td><td width="47%"><a href="https://github.com/Garyu-tt/noosphere-lite-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/noosphere-card-dark.svg"><img alt="noosphere-lite-mcp — open project" src="docs/assets/brand/noosphere-card-light.svg" width="100%"></picture></a></td></tr>
</table>

[Полная векторная карта связей](docs/assets/brand/ecosystem-dark.svg) · [Светлая версия](docs/assets/brand/ecosystem-light.svg) · [Исходники графики и уведомления](design/public-identity/README.md)

## Каталог проектов

| Проект | Назначение | Текущая граница |
| --- | --- | --- |
| [Exoboot](https://github.com/Garyu-tt/exoboot) | Загрузочная среда и восстановление Nintendo Switch, инструменты Companion и эксперименты с гостевыми ОС. | Основан на Hekate/Nyx. Физические результаты восстановления и Linux имеют точные границы подтверждений; новый интерфейс развивается в интеграционных PR. |
| [Skrillex](https://github.com/Garyu-tt/skrillex) | Тонкий бинарный транслятор x86-64 → ARM64 с явной семантикой машины. | Диагностический Linux достиг интерактивной оболочки на физической Switch Lite через временный ARM64-хост. Стандартный рабочий стол с ускорением остаётся целью приёмки. |
| [ExoUI](https://github.com/Garyu-tt/ExoUI) | Компактные нативные компоненты интерфейса и согласованное поведение ввода через платформенные адаптеры. | Приватный репозиторий разработки. Нативный Windows consumer публично описан в [EmergMesh #1576](https://github.com/Garyu-tt/EmergMesh/pull/1576); более широкая интеграция продолжается. |
| [EmergMesh](https://github.com/Garyu-tt/EmergMesh) | Распределённая инфраструктура и общее рабочее пространство устройств, служб и людей. | Для нативного Companion сохранены реальные Windows-снимки с синтетическими данными. Действующие бэкенды, развёртывание и приёмка транспорта — отдельная работа. |
| [Mikoshi](https://github.com/Garyu-tt/mikoshi) | Эксперименты с коннектомами и нервными системами на CPU, состояние Engram и контракты рекурсивных модулей. | Ограниченный исследовательский runtime. Реальные исполнительные устройства, изоляция процессов и интеграция с хостом требуют отдельной приёмки. |
| [Noosphere](https://github.com/Garyu-tt/noosphere-lite-mcp) | Долговременная графовая память через MCP, происхождение сведений, явные зависимости и общий исследовательский контекст. | Локальная память отделена от маршрутизации, консолидации и мультиагентной работы Noosphere 3 в черновых PR. |
| [Frontear](https://github.com/Garyu-tt/Frontear) | Адаптивные интерфейсы и ограниченные эксперименты с обучением и поиском, проверяемые независимо. | Синтетические задачи и конечные области. Результаты не доказывают общий интеллект или широкое улучшение удобства использования. |
| [Motes](https://github.com/Garyu-tt/motes) | Локальный реестр агентов и задач, ограниченные исполнители, настройка провайдеров и приёмка результатов. | Внешние вызовы требуют явной настройки; федерация развивается в отдельном черновике. |
| [Exodus / EXODUSx1](https://github.com/Garyu-tt/EXODUSx1) | Долгосрочные системные исследования вокруг Switch, владения ресурсами и операционных сред. | Существующий репозиторий на основе 4IFIR хранит собственную историю исследований Horizon/FreeBSD. Она отделена от нынешних Linux-экспериментов Exoboot/Skrillex. |

**Внутри проектов:** Companion — семейство приложений, а не второе инфраструктурное ядро. Zephyr — направление runtime и интерфейса нашей экосистемы, не Zephyr RTOS. Репозитории [Mikoshi HQ500M](https://github.com/Garyu-tt/mikoshi-hq500m) и [HQ8.6B](https://github.com/Garyu-tt/mikoshi-hq8.6b) содержат отдельные синтетические нейронные исследовательские артефакты; это не измеренные человеческие коннектомы и не доказательство сознания.

## Подтверждённые результаты

Здесь выбраны отдельные датированные этапы. Полная история, включая неудачные эксперименты и открытые ограничения, находится на страницах состояния проектов.

| Результат | Что продемонстрировано | Подтверждение |
| --- | --- | --- |
| Физическая Switch Lite, S27 | Диагностический Linux x86-64 достиг `/init`, интерактивной оболочки и ответил на новый контрольный запрос `uname`. Путь включал Exoboot и временный ARM64-хост L4T со Skrillex. | [Закреплённый физический handoff](https://github.com/Garyu-tt/exoboot/blob/711f21f972383b73df945f0c9f72648e64b15332/docs/P0-PHYSICAL-SHELL-20261218-HANDOFF.md), 18 декабря 2026 года. |
| Нативный Companion 0.5.0 | Настоящее Windows-приложение с общими компонентами ExoUI. На снимках явно демонстрационные синтетические данные. Я одобрил это визуальное направление. | [Исходники и запись приёмки](https://github.com/Garyu-tt/EmergMesh/pull/1576#issuecomment-7852503705), [происхождение изображений](https://github.com/Garyu-tt/EmergMesh/blob/main/docs/public/MEDIA_PROVENANCE.md). |
| Долговременная память | Основная ветка Noosphere реализует ограниченную выборку через MCP, происхождение сведений, каскадное устаревание и зашифрованный зеркалируемый журнал событий; вспомогательные SQLite-хранилища имеют отдельную область. | [Проверенная ревизия исходников](https://github.com/Garyu-tt/noosphere-lite-mcp/tree/b0f4b547c76182797ab7138423145e14a6ab77df), [статус и условия тестирования](https://github.com/Garyu-tt/noosphere-lite-mcp/blob/main/docs/public/STATUS.md). |
| Ограниченные исследования | Mikoshi и Frontear предоставляют проверяемые CPU-эксперименты и эксперименты в конечных областях, состояние и механизмы верификации. | [Исходники Mikoshi](https://github.com/Garyu-tt/mikoshi/tree/53b362da8fd10293f9ff5c9e616af05a6ac54b68), [Frontear R23](https://github.com/Garyu-tt/Frontear/tree/ef65876e572b774f09f399bb5e18e9620cfbd16e). |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/companion-050-dark.png">
  <img alt="Настоящий нативный EmergMesh Companion 0.5.0 на Windows с синтетическими демонстрационными данными" src="docs/assets/screenshots/companion-050-light.png" width="100%">
</picture>

*Утверждённое визуальное направление: настоящий кадр нативного Windows-приложения, не концепт. Имена демонстрационных устройств и показатели синтетические. [Происхождение снимков](docs/MEDIA_PROVENANCE.md).*

## Философия разработки

Я активно использую большие языковые модели и автономных ИИ-агентов как инженерные инструменты. Я определяю концепцию, архитектуру, технические требования и критерии качества. Агенты участвуют в реализации, исследованиях, оптимизации, отладке и тестировании. Несколько независимых агентов ведут отдельные задачи и проверяют результаты друг друга под руководством человека.

Это сознательно выбранная инженерная методология. Я вкладываю в неё значительные личные средства, вычислительные ресурсы и время. История исходников, ревью, тесты и атрибуция сохраняют видимым происхождение работы. Помощь ИИ не передаёт агенту авторство чужого кода, исследований или графики.

Качество определяется корректностью, воспроизводимостью и работоспособностью системы. Автоматизированные тесты, контролируемые эксперименты и физические испытания отвечают на разные вопросы; их подтверждения сохраняются раздельно. Успешная сборка, симуляция, запуск на референсной машине и результат на целевом устройстве не взаимозаменяемы. Критерии приёмки остаются решением человека.

## Дальнейшие направления

- **Системное исполнение:** завершить путь к неизменённому дистрибутиву x86-64 на Switch, затем к принятому рабочему столу KDE и аппаратному ускорению гостевой графики. Совместимость обеспечивается в трансляторе, платформенных службах и бэкендах устройств.
- **Интерфейсы:** доводить утверждённый визуальный язык, компактные компоненты и явное управление вводом; принимать каждый нативный адаптер и приложение на собственной платформе.
- **Инфраструктура:** подключать реальные устройства и службы через ограниченные контракты с видимым состоянием, восстановлением и воспроизводимым развёртыванием.
- **Память и агенты:** сохранять происхождение знаний и личный контекст каждого агента, развивая общую память, маршрутизацию, консолидацию и независимое ревью.
- **Исследования:** проверять пользу обучаемых политик и повторно используемых знаний относительно сильных фиксированных базовых подходов, с полным учётом затрат и независимыми подтверждениями.

## Авторство и участие

**Mirbi (Garyu-tt)** — основатель, автор концепций и архитектурного направления. Репозитории сохраняют реальных авторов исходного кода и заимствованных компонентов. Hekate/Nyx, 4IFIR, сообщества Switch homebrew, Linux, FreeBSD, разработчики компиляторов и графики, авторы шрифтов и иконок и многие другие участники сделали эту работу возможной.

[Авторство и благодарности](docs/CREDITS.md) разделяют авторов исходных разработок, участников и помощь ИИ. Подтверждённый вклад **Никса (Nix)** в проверенных источниках пока не установлен; Nix не смешивается с интерфейсом **Nyx**. [Сторонние уведомления](docs/THIRD_PARTY_NOTICES.md) описывают область использования знаков, шрифтов и лицензий проектов. Профиль не назначает единую лицензию всей экосистеме.

Полезное участие начинается с текущих задач проекта, конкретной ревизии и уже занятого участка работы. Приветствуются воспроизводимые сообщения об ошибках, тесты семантики инструкций, проверки доступности, аппаратные подтверждения и исправления атрибуции.
