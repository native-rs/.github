<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./media/org-dark.svg">
  <img src="./media/org-light.svg" alt="native. — утилиты для Windows 11 на Rust" width="100%">
</picture>

Набор утилит для Windows 11, которые заменяют штатные инструменты системы. Написаны на Rust и GPUI, выглядят как одно целое и работают через общий системный слой.

Всё в разработке. Готовых сборок пока нет.

## Компоненты

| | Компонент | Что делает |
| :---: | :--- | :--- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/path-dark.svg"><img src="./media/path-light.svg" width="24" height="24" alt=""></picture> | **Path** | Файловый менеджер |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/clip-dark.svg"><img src="./media/clip-light.svg" width="24" height="24" alt=""></picture> | **Clip** | История буфера обмена |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/run-dark.svg"><img src="./media/run-light.svg" width="24" height="24" alt=""></picture> | **Run** | Запуск программ и поиск |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/ctrl-dark.svg"><img src="./media/ctrl-light.svg" width="24" height="24" alt=""></picture> | **Ctrl** | Быстрые настройки: звук, яркость, сеть |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/shift-dark.svg"><img src="./media/shift-light.svg" width="24" height="24" alt=""></picture> | **Shift** | Раскладка окон |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/flow-dark.svg"><img src="./media/flow-light.svg" width="24" height="24" alt=""></picture> | **Flow** | Копирование и перенос файлов, очередь операций |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/srez-dark.svg"><img src="./media/srez-light.svg" width="24" height="24" alt=""></picture> | **Srez** | Снимки экрана и пометки |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/hub-dark.svg"><img src="./media/hub-light.svg" width="24" height="24" alt=""></picture> | **Hub** | Установка и обновление компонентов |

Ранние прототипы на прежней основе: [Srez](https://github.com/svlktv/srez/releases/latest) и [Buffer](https://github.com/svlktv/buffer/releases/latest), из которого вырастет Clip.

## Основа

| | Слой | Что в нём |
| :---: | :--- | :--- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/design-dark.svg"><img src="./media/design-light.svg" width="24" height="24" alt=""></picture> | `design` | Токены, правила интерфейса и айдентика |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/sdk-dark.svg"><img src="./media/sdk-light.svg" width="24" height="24" alt=""></picture> | `sdk` | Общие Rust-библиотеки и набор GPUI-компонентов |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/bridge-dark.svg"><img src="./media/bridge-light.svg" width="24" height="24" alt=""></picture> | `bridge` | Интеграция с Windows и локальный IPC |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/benchmarks-dark.svg"><img src="./media/benchmarks-light.svg" width="24" height="24" alt=""></picture> | `benchmarks` | Воспроизводимые замеры |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/website-dark.svg"><img src="./media/website-light.svg" width="24" height="24" alt=""></picture> | `website` | Сайт и загрузки |
