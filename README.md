[![Конструктор работает](https://img.shields.io/badge/Конструктор-работает-success.svg?style=flat-square)](https://eaststandart.github.io/comment-builder/)
[![Текущая версия](https://img.shields.io/github/v/release/eaststandart/techlab-comment-builder.svg?label=Версия&style=flat-square&color=blue)](https://github.com/eaststandart/techlab-comment-builder/releases/latest)
[![Журнал изменений](https://img.shields.io/badge/История-Changelog-orange.svg?style=flat-square)](CHANGELOG.md)
[![Дискуссии активны](https://img.shields.io/badge/Дискуссии-активны-red.svg?style=flat-square&logo=github)](https://github.com/eaststandart/eaststandart.github.io/discussions/)
[![Планы развития](https://img.shields.io/badge/Планы-Roadmap-yellow.svg?style=flat-square)](ROADMAP.md)
[![Лицензия проекта](https://img.shields.io/github/license/eaststandart/techlab-comment-builder?label=Лицензия&style=flat-square&color=teal)](LICENSE)

<h1 align="center">
    💬 Система автоматизации комментариев
</h1>

<p align="center"> 
    <i>An automated gateway (GitOps) for processing and publishing media comments to GitHub Discussions.</i>
</p>

Этот репозиторий выполняет роль изолированного буферного шлюза и сервера автоматической обработки комментариев с фотографиями и видеоматериалами для дискуссий детско-юношеского инженерного клуба во Владивостоке. Проект развернут на платформе [Творческой лаборатории познавательного развития](https://eaststandart.github.io/).

### Зачем создан этот репозиторий

1. **Безопасность и разграничение прав:** Авторы имеют доступ на запись только в репозиторий `techlab-comment-builder` для редактирования своих комментариев и отправки их для публикации. Доступ к основному репозиторию сайта (`eaststandart.github.io`) для них закрыт.
2. **Изоляция данных:** Исключена ситуация, когда случайное или ошибочное изменение кода сайта может привести к потере или повреждению комментариев и медиафайлов.

### Как это работает (Краткая логика системы)

Система принимает материалы двумя способами и передает подготовленные комментарии в дискуссии платформы:

1. **Подготовка и отправка:** автор создает комментарий в веб-форме Лаборатории или готовит Markdown-манифест и вложения в Obsidian. Комплект поступает в папку `_input/` этого репозитория.
2. **Автоматическая обработка:** GitHub Actions запускает Python-модули, которые проверяют манифест и комплектность вложений, подготавливают имена файлов и оптимизируют фотографии и видео.
3. **Передача на публикацию:** готовый комплект поступает в `_output/`. Система уведомляет основной сайт, после чего его автоматизация забирает материалы и публикует комментарий в GitHub Discussions.

*Примечание: комплекты обрабатываются последовательно. Следующий комплект передается на обработку после освобождения выходного шлюза `_output/`.*

## ЧАСТЬ 1: Серверная автоматизация и буфер данных (`techlab-comment-builder`)

В этой части находятся сценарий GitHub Actions, управляющие Python-модули, специализированные модули обработки манифестов и медиаматериалов, а также входной и выходной буферы.

### 📂 Структура репозитория

<pre>
[techlab-comment-builder]
├── 📂 <a href=".github/workflows/">.github/workflows/</a>    # Сценарии запуска автоматизации (GitHub Actions)
├── 📂 <a href="_actions/">_actions/</a>             # Скрипты Python и модули обработки комплектов
├── 📂 <a href="_data/">_data/</a>                # YAML-конфигурации преподавателей и параметры публикации
├── 📂 <a href="docs/">docs/</a>                 # Руководства по оформлению комментариев для Discussions
├── 📁 _input/               # Входные манифесты и исходные вложения
├── 📁 _output/              # Выходной шлюз подготовленных комплектов
├── 📁 _published/           # Образцы манифестов и тестовые медиаматериалы
└── README.md                # Общее описание архитектуры и работы репозитория
</pre>

#### Назначение директорий

* **`.github/workflows/`** — сценарии GitHub Actions. Управляют запуском главного диспетчера при поступлении Markdown-манифеста в `_input/`.
* **`_actions/`** — Python-модули. Содержат логику управления очередью, предварительной проверки манифестов, анализа комплектов, переименования и сжатия медиаматериалов.
* **`_data/`** — YAML-конфигурации преподавателей. Содержат индивидуальные параметры публикации и адресатов уведомлений; настройки из конфигурации дополняют Front Matter манифеста только при отсутствии соответствующих полей в самом манифесте.
* **`docs/`** — руководства по оформлению комментариев для разных типов GitHub Discussions: заполнение полей конструктора, структура публикации, Markdown-разметка, медиаматериалы, теги и примеры.
* **`_input/`** — входная папка для Markdown-манифестов и связанных с ними фотографий и видео.
* **`_output/`** — выходной шлюз для подготовленного комплекта, ожидающего передачи основному сайту.
* **`_published/`** — служебная папка с образцом манифеста и тестовыми файлами для проверки обработки.

### Назначение подсистем

* **[Сценарии автоматизации](.github/workflows/README.md)** — описание workflow `comment_builder.yml`, условий запуска, окружения и последовательности вызова диспетчера.
* **[Управляющие скрипты Python](_actions/README.md)** — описание главного диспетчера, обработчика, анализатора, предварительной обработки манифестов, переименователя и медиакомпрессоров.

## ЧАСТЬ 2: Клиентский интерфейс и публикация (\`eaststandart.github.io\`)

Основной сайт обеспечивает создание комментариев через веб-интерфейс, получение подготовленных комплектов из буферного репозитория и их публикацию в GitHub Discussions. В этой части описаны компоненты клиентского интерфейса и серверной обработки, расположенные в репозитории сайта.

### Структура папок и компонентов

<pre>
[eaststandart.github.io]
├── 📂 .github/workflows/
│   └── <a href="https://github.com/eaststandart/eaststandart.github.io/blob/main/.github/workflows/comment-builder.yml">comment-builder.yml</a>       # Приём сигнала и запуск публикации комментариев
├── 📂 _actions/
│   └── <a href="https://github.com/eaststandart/eaststandart.github.io/tree/main/_actions/comment_builder/">comment_builder/</a>          # Серверные Python-модули обработки и публикации
├── 📂 _includes/
│   └── <a href="https://github.com/eaststandart/eaststandart.github.io/blob/main/_includes/comment-builder.liquid">comment-builder.liquid</a>    # Шаблон разметки интерфейса
├── 📂 _pages/
│   └── <a href="https://github.com/eaststandart/eaststandart.github.io/blob/main/_pages/comment-builder.md">comment-builder.md</a>        # Страница Конструктора комментариев
└── 📂 assets/
    ├── 📂 css/
    │   └── <a href="https://github.com/eaststandart/eaststandart.github.io/blob/main/assets/css/comment-builder.css">comment-builder.css</a>      # Стили интерфейса
    └── 📂 js/
        └── <a href="https://github.com/eaststandart/eaststandart.github.io/tree/main/assets/js/comment-builder/">comment-builder/</a>          # Клиентские JavaScript-модули
</pre>

### Автоматизация и конвейеры (GitHub Actions)

*   **[`comment-builder.yml`](https://github.com/eaststandart/eaststandart.github.io/blob/main/.github/workflows/comment-builder.yml) (Приём сигнала и публикация комментариев)**
    *   **Когда запускается:** При получении события `repository_dispatch` с типом `comment-notify`, отправленного репозиторием `eaststandart/techlab-comment-builder` после подготовки комплекта в выходном шлюзе.
    *   **Что делает:** Загружает репозиторий сайта, настраивает Python 3.10, устанавливает библиотеку `requests` и запускает главный диспетчер `_actions/comment_builder/comment_builder.py`.
    *   **Последовательность обработки:** Диспетчер получает комплект из `_output` буферного репозитория, загружает медиаматериалы в GitHub Attachments, выбирает форматтер по номеру Discussion и публикует комментарий. После публикации выполняются настроенные Telegram- и WhatsApp-уведомления, архивирование манифеста в `_published` репозитория Конструктора и очистка обработанного комплекта.
    *   **Защита от параллельной работы:** Использует группу concurrency `comment-builder-receiver` с параметром `cancel-in-progress: false`. Уже запущенная обработка не отменяется при поступлении нового сигнала.
    *   **Права и секреты:** Запрашивает разрешения `contents: write` и `discussions: write`. В окружение диспетчера передаются `GITHUB_TOKEN`, `MY_ADMIN_TOKEN`, `TELEGRAM_BOT_TOKEN`, `GREEN_API_ID` и `GREEN_API_TOKEN` из GitHub Secrets.

### Автономные подсистемы фронтенда и бэкенда

*   **[Клиентские JavaScript-модули](https://github.com/eaststandart/eaststandart.github.io/tree/main/assets/js/comment-builder/) (`assets/js/comment-builder/`)**
    *   **Описание:** Цепочка из 16 модулей, обеспечивающая авторизацию, управление формой и черновиками, работу с текстовыми и медиаблоками, формирование Markdown-манифеста, сохранение данных и загрузку медиафайлов в буферный репозиторий.
    *   *Подробная структура, последовательность подключения и назначение модулей приведены в [локальном README](https://github.com/eaststandart/eaststandart.github.io/blob/main/assets/js/comment-builder/README.md).*

*   **[Серверные Python-модули](https://github.com/eaststandart/eaststandart.github.io/tree/main/_actions/comment_builder/) (`_actions/comment_builder/`)**
    *   **Описание:** Подсистема получения и проверки подготовленных комплектов, загрузки медиаматериалов, выбора форматтера и публикации комментариев в GitHub Discussions. Также выполняет настроенные уведомления, архивирование манифестов и очистку обработанных данных.
    *   *Подробная архитектура конвейера и спецификация модулей приведены в [локальном README](https://github.com/eaststandart/eaststandart.github.io/blob/main/_actions/comment_builder/README.md).*

### Системные модули разметки и стилей

*   **[`comment-builder.md`](https://github.com/eaststandart/eaststandart.github.io/blob/main/_pages/comment-builder.md) (Страница Конструктора комментариев)**
    *   **Назначение:** Определяет страницу Конструктора в Jekyll, подключает шаблон интерфейса и индивидуальные стили, а также содержит инструкцию для преподавателей по получению доступа и настройке GitHub-токена.

*   **[`comment-builder.liquid`](https://github.com/eaststandart/eaststandart.github.io/blob/main/_includes/comment-builder.liquid) (Шаблон интерфейса)**
    *   **Назначение:** Формирует HTML-разметку интерфейса: блок авторизации, параметры комментария, выбор черновиков, текстовые и медиаблоки, элементы сохранения и публикации, а также регламент работы с Конструктором.

*   **[`comment-builder.css`](https://github.com/eaststandart/eaststandart.github.io/blob/main/assets/css/comment-builder.css) (Стили интерфейса)**
    *   **Назначение:** Оформляет блоки авторизации и формы, поля ввода, медиаблоки, списки файлов и элементы управления сохранением и публикацией. Стили ограничены областью интерфейса Конструктора.

## ⚖️ Лицензирование и правообладание

Все материалы Творческой лаборатории (включая код, инструкции, схемы, чертежи и фотографии), а также права на уникальное наименование проекта защищены.

Полные юридические условия, правила копирования контента и статус происхождения наименования Клуба зафиксированы в документах:

- Лицензия проекта [LICENSE](LICENSE) (CC BY 4.0) 👈
- Правовая информация и условия использования [TRADEMARKS](TRADEMARKS.md) 👈

Пожалуйста, ознакомьтесь с этими документами перед копированием материалов или использованием имени Клуба в своей деятельности.

## 🤝 Соавторство и вклад в развитие проекта

Мы открыты для сотрудничества и приветствуем участие в проекте! Настройка процесса разработки, типовые задачи и алгоритм внесения правок описаны в файле [CONTRIBUTING.md](CONTRIBUTING.md).

Вы можете свободно использовать архитектуру конструктора в своих целях и адаптировать её для учебных и образовательных учреждений под свой рабочий процесс, сделав форк репозиториев фронтенда [eaststandart.github.io](https://eaststandart.github.io/) и базы данных [techlab-comment-builder](https://github.com/eaststandart/techlab-comment-builder).

**Сообщество Лаборатории приветствует развитие открытого инженерного образования и будет радо, если наши наработки помогут вашему кружку или клубу!**
