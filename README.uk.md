[English](README.md) · [Русский](README.ru.md) · [**Українська**](README.uk.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/mirbi-banner-dark.svg">
  <img alt="Mirbi — незалежна системна розробка" src="docs/assets/brand/mirbi-banner-light.svg" width="100%">
</picture>

Я — **Mirbi (Garyu-tt)**, незалежний розробник, системний архітектор і дослідник. Я заснував перелічені нижче проєкти, визначаю їхні концепції та архітектурний напрям. Моя робота поєднує низькорівневе виконання, компактні інтерфейси, розподілену інфраструктуру й довготривалі дослідження за участю ШІ.

Я хочу створювати системи зі зрозумілим розподілом відповідальності, перевірюваною поведінкою й результатами, які інший інженер зможе відтворити. Кожен проєкт має власне завдання. Їхня інтеграція розвивається через явні контракти та задокументовані експерименти.

[Каталог проєктів](#каталог-проєктів) · [Підтверджені результати](#підтверджені-результати) · [Філософія розробки](#філософія-розробки) · [Авторство](docs/CREDITS.md)

## Екосистема

Кожна векторна картка — посилання. Пунктир позначає зв'язок між проєктами й не означає, що всю систему вже розгорнуто. **Доступ до репозиторію ExoUI поки обмежений.**

<table>
<tr><td width="47%"><a href="https://github.com/Garyu-tt/exoboot"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/exoboot-card-dark.svg"><img alt="exoboot — open project" src="docs/assets/brand/exoboot-card-light.svg" width="100%"></picture></a></td><td width="6%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/relationship-dark.svg"><img alt="Related projects" src="docs/assets/brand/relationship-light.svg" width="100%"></picture></td><td width="47%"><a href="https://github.com/Garyu-tt/skrillex"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/skrillex-card-dark.svg"><img alt="skrillex — open project" src="docs/assets/brand/skrillex-card-light.svg" width="100%"></picture></a></td></tr>
<tr><td width="47%"><a href="https://github.com/Garyu-tt/ExoUI"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/exoui-card-dark.svg"><img alt="ExoUI — репозиторій з обмеженим доступом" src="docs/assets/brand/exoui-card-light.svg" width="100%"></picture></a></td><td width="6%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/relationship-dark.svg"><img alt="Related projects" src="docs/assets/brand/relationship-light.svg" width="100%"></picture></td><td width="47%"><a href="https://github.com/Garyu-tt/EmergMesh"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/emergmesh-card-dark.svg"><img alt="EmergMesh — open project" src="docs/assets/brand/emergmesh-card-light.svg" width="100%"></picture></a></td></tr>
<tr><td width="47%"><a href="https://github.com/Garyu-tt/mikoshi"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/mikoshi-card-dark.svg"><img alt="mikoshi — open project" src="docs/assets/brand/mikoshi-card-light.svg" width="100%"></picture></a></td><td width="6%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/relationship-dark.svg"><img alt="Related projects" src="docs/assets/brand/relationship-light.svg" width="100%"></picture></td><td width="47%"><a href="https://github.com/Garyu-tt/noosphere-lite-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/noosphere-card-dark.svg"><img alt="noosphere-lite-mcp — open project" src="docs/assets/brand/noosphere-card-light.svg" width="100%"></picture></a></td></tr>
</table>

[Повна векторна карта зв'язків](docs/assets/brand/ecosystem-dark.svg) · [Світла версія](docs/assets/brand/ecosystem-light.svg) · [Джерела графіки й повідомлення](design/public-identity/README.md)

## Каталог проєктів

| Проєкт | Призначення | Поточна межа |
| --- | --- | --- |
| [Exoboot](https://github.com/Garyu-tt/exoboot) | Завантажувальне середовище й відновлення Nintendo Switch, інструменти Companion та експерименти з гостьовими ОС. | Заснований на Hekate/Nyx. Фізичні результати відновлення й Linux мають точні межі підтверджень; новий інтерфейс розвивається в інтеграційних PR. |
| [Skrillex](https://github.com/Garyu-tt/skrillex) | Тонкий бінарний транслятор x86-64 → ARM64 з явною семантикою машини. | Діагностичний Linux досяг інтерактивної оболонки на фізичній Switch Lite через тимчасовий ARM64-хост. Стандартний робочий стіл із прискоренням залишається метою приймання. |
| [ExoUI](https://github.com/Garyu-tt/ExoUI) | Компактні нативні компоненти інтерфейсу й узгоджена поведінка введення через платформні адаптери. | Приватний репозиторій розробки. Нативний Windows consumer публічно описаний в [EmergMesh #1576](https://github.com/Garyu-tt/EmergMesh/pull/1576); ширша інтеграція триває. |
| [EmergMesh](https://github.com/Garyu-tt/EmergMesh) | Розподілена інфраструктура та спільний робочий простір пристроїв, служб і людей. | Для нативного Companion збережено справжні Windows-знімки із синтетичними даними. Дієві бекенди, розгортання й приймання транспорту — окрема робота. |
| [Mikoshi](https://github.com/Garyu-tt/mikoshi) | Експерименти з коннектомами й нервовими системами на CPU, стан Engram і контракти рекурсивних модулів. | Обмежений дослідницький runtime. Реальні виконавчі пристрої, ізоляція процесів та інтеграція з хостом потребують окремого приймання. |
| [Noosphere](https://github.com/Garyu-tt/noosphere-lite-mcp) | Довготривала графова пам'ять через MCP, походження відомостей, явні залежності та спільний дослідницький контекст. | Локальна пам'ять відокремлена від маршрутизації, консолідації та мультиагентної роботи Noosphere 3 у чернеткових PR. |
| [Frontear](https://github.com/Garyu-tt/Frontear) | Адаптивні інтерфейси й обмежені експерименти з навчанням і пошуком, що перевіряються незалежно. | Синтетичні завдання та скінченні області. Результати не доводять загальний інтелект або широке поліпшення зручності користування. |
| [Motes](https://github.com/Garyu-tt/motes) | Локальний реєстр агентів і завдань, обмежені виконавці, налаштування провайдерів та приймання результатів. | Зовнішні виклики потребують явного налаштування; федерація розвивається в окремій чернетці. |
| [Exodus / EXODUSx1](https://github.com/Garyu-tt/EXODUSx1) | Довгострокові системні дослідження навколо Switch, володіння ресурсами й операційних середовищ. | Наявний репозиторій на основі 4IFIR зберігає власну історію досліджень Horizon/FreeBSD. Вона відокремлена від нинішніх Linux-експериментів Exoboot/Skrillex. |

**Усередині проєктів:** Companion — родина застосунків, а не друге інфраструктурне ядро. Zephyr — напрям runtime та інтерфейсу нашої екосистеми, не Zephyr RTOS. Репозиторії [Mikoshi HQ500M](https://github.com/Garyu-tt/mikoshi-hq500m) і [HQ8.6B](https://github.com/Garyu-tt/mikoshi-hq8.6b) містять окремі синтетичні нейронні дослідницькі артефакти; це не виміряні людські коннектоми й не доказ свідомості.

## Підтверджені результати

Тут вибрано окремі датовані етапи. Повна історія, включно з невдалими експериментами й відкритими обмеженнями, міститься на сторінках стану проєктів.

| Результат | Що продемонстровано | Підтвердження |
| --- | --- | --- |
| Фізична Switch Lite, S27 | Діагностичний Linux x86-64 досяг `/init`, інтерактивної оболонки й відповів на новий контрольний запит `uname`. Шлях включав Exoboot і тимчасовий ARM64-хост L4T зі Skrillex. | [Закріплений фізичний handoff](https://github.com/Garyu-tt/exoboot/blob/711f21f972383b73df945f0c9f72648e64b15332/docs/P0-PHYSICAL-SHELL-20261218-HANDOFF.md), 18 грудня 2026 року. |
| Нативний Companion 0.5.0 | Справжній Windows-застосунок зі спільними компонентами ExoUI. На знімках явно демонстраційні синтетичні дані. Я схвалив цей візуальний напрям. | [Джерела й запис приймання](https://github.com/Garyu-tt/EmergMesh/pull/1576#issuecomment-7852503705), [походження зображень](https://github.com/Garyu-tt/EmergMesh/blob/main/docs/public/MEDIA_PROVENANCE.md). |
| Довготривала пам'ять | Основна гілка Noosphere реалізує обмежену вибірку через MCP, походження відомостей, каскадне застарівання та зашифрований дзеркальований журнал подій; допоміжні SQLite-сховища мають окрему область. | [Перевірена ревізія джерел](https://github.com/Garyu-tt/noosphere-lite-mcp/tree/b0f4b547c76182797ab7138423145e14a6ab77df), [стан і умови тестування](https://github.com/Garyu-tt/noosphere-lite-mcp/blob/main/docs/public/STATUS.md). |
| Обмежені дослідження | Mikoshi та Frontear надають перевірювані CPU-експерименти й експерименти у скінченних областях, стан і механізми верифікації. | [Джерела Mikoshi](https://github.com/Garyu-tt/mikoshi/tree/53b362da8fd10293f9ff5c9e616af05a6ac54b68), [Frontear R23](https://github.com/Garyu-tt/Frontear/tree/ef65876e572b774f09f399bb5e18e9620cfbd16e). |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/companion-050-dark.png">
  <img alt="Справжній нативний EmergMesh Companion 0.5.0 на Windows із синтетичними демонстраційними даними" src="docs/assets/screenshots/companion-050-light.png" width="100%">
</picture>

*Схвалений візуальний напрям: справжній кадр нативного Windows-застосунку, не концепт. Імена демонстраційних пристроїв і показники синтетичні. [Походження знімків](docs/MEDIA_PROVENANCE.md).*

## Філософія розробки

Я активно використовую великі мовні моделі та автономних ШІ-агентів як інженерні інструменти. Я визначаю концепцію, архітектуру, технічні вимоги й критерії якості. Агенти беруть участь у реалізації, дослідженнях, оптимізації, налагодженні та тестуванні. Кілька незалежних агентів ведуть окремі завдання й перевіряють результати одне одного під керівництвом людини.

Це свідомо обрана інженерна методологія. Я вкладаю в неї значні особисті кошти, обчислювальні ресурси та час. Історія джерел, рев'ю, тести й атрибуція зберігають видимим походження роботи. Допомога ШІ не передає агенту авторство чужого коду, досліджень чи графіки.

Якість визначається коректністю, відтворюваністю та працездатністю системи. Автоматизовані тести, контрольовані експерименти й фізичні випробування відповідають на різні запитання; їхні підтвердження зберігаються окремо. Успішне збирання, симуляція, запуск на референсній машині й результат на цільовому пристрої не взаємозамінні. Критерії приймання залишаються рішенням людини.

## Подальші напрями

- **Системне виконання:** завершити шлях до незміненого дистрибутива x86-64 на Switch, потім до прийнятого робочого столу KDE й апаратного прискорення гостьової графіки. Сумісність забезпечується у трансляторі, платформних службах і бекендах пристроїв.
- **Інтерфейси:** удосконалювати схвалену візуальну мову, компактні компоненти й явне керування введенням; приймати кожен нативний адаптер і застосунок на власній платформі.
- **Інфраструктура:** підключати реальні пристрої та служби через обмежені контракти з видимим станом, відновленням і відтворюваним розгортанням.
- **Пам'ять і агенти:** зберігати походження знань та особистий контекст кожного агента, розвиваючи спільну пам'ять, маршрутизацію, консолідацію й незалежне рев'ю.
- **Дослідження:** перевіряти користь навчених політик і повторно використовуваних знань відносно сильних фіксованих базових підходів, із повним обліком витрат і незалежними підтвердженнями.

## Авторство й участь

**Mirbi (Garyu-tt)** — засновник, автор концепцій та архітектурного напряму. Репозиторії зберігають справжніх авторів вихідного коду й запозичених компонентів. Hekate/Nyx, 4IFIR, спільноти Switch homebrew, Linux, FreeBSD, розробники компіляторів і графіки, автори шрифтів та іконок і багато інших учасників зробили цю роботу можливою.

[Авторство й подяки](docs/CREDITS.md) розділяють авторів вихідних розробок, учасників і допомогу ШІ. Підтверджений внесок **Нікса (Nix)** у перевірених джерелах поки не встановлено; Nix не змішується з інтерфейсом **Nyx**. [Сторонні повідомлення](docs/THIRD_PARTY_NOTICES.md) описують область використання знаків, шрифтів і ліцензій проєктів. Профіль не призначає єдину ліцензію всій екосистемі.

Корисна участь починається з поточних завдань проєкту, конкретної ревізії та вже зайнятої ділянки роботи. Вітаються відтворювані повідомлення про помилки, тести семантики інструкцій, перевірки доступності, апаратні підтвердження й виправлення атрибуції.
