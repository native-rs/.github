<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./media/org-dark.svg">
  <img src="./media/org-light.svg" alt="native. — утилиты для Windows 11 на Rust" width="100%">
</picture>

Инструменты для Windows 11. Сними фрагмент экрана, отметь важное и вернись к тому, что скопировал раньше.

## Скачать

| Утилита | Выпуск |
| --- | --- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/srez-dark.svg"><img src="./media/srez-light.svg" width="24" height="24" alt=""></picture> **Срез** | [Скачать для Windows](https://github.com/svlktv/srez/releases/latest) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/clip-dark.svg"><img src="./media/clip-light.svg" width="24" height="24" alt=""></picture> **Буфер** | [Скачать для Windows](https://github.com/svlktv/buffer/releases/latest) |

## Компоненты

В каталоге собраны и выпущенные программы, и планы. Публичные установщики есть у двух утилит из таблицы выше.

| | Компонент | Что делает |
| :---: | :--- | :--- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/path-dark.svg"><img src="./media/path-light.svg" width="24" height="24" alt=""></picture> | **Path** | Файловый менеджер |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/clip-dark.svg"><img src="./media/clip-light.svg" width="24" height="24" alt=""></picture> | **Clip** | История буфера обмена |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/run-dark.svg"><img src="./media/run-light.svg" width="24" height="24" alt=""></picture> | **Run** | Запуск программ и поиск |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/ctrl-dark.svg"><img src="./media/ctrl-light.svg" width="24" height="24" alt=""></picture> | **Ctrl** | Быстрые настройки: звук, яркость, сеть |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/shift-dark.svg"><img src="./media/shift-light.svg" width="24" height="24" alt=""></picture> | **Shift** | Раскладка окон |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/pack-dark.svg"><img src="./media/pack-light.svg" width="24" height="24" alt=""></picture> | **Pack** | Просмотр, создание и распаковка ZIP |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/flow-dark.svg"><img src="./media/flow-light.svg" width="24" height="24" alt=""></picture> | **Flow** | Копирование и перенос файлов, очередь операций |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/srez-dark.svg"><img src="./media/srez-light.svg" width="24" height="24" alt=""></picture> | **Srez** | Снимки, разметка и запись экрана |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/hub-dark.svg"><img src="./media/hub-light.svg" width="24" height="24" alt=""></picture> | **Hub** | Установка и обновление компонентов |

Срез доступен по ссылке выше. Clip продолжит развитие Буфера. Path и Pack проходят закрытую проверку.

## Основа

| | Слой | Что в нём |
| :---: | :--- | :--- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/design-dark.svg"><img src="./media/design-light.svg" width="24" height="24" alt=""></picture> | `design` | Токены, правила интерфейса и айдентика |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/sdk-dark.svg"><img src="./media/sdk-light.svg" width="24" height="24" alt=""></picture> | `sdk` | Общие Rust-библиотеки и набор GPUI-компонентов |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/bridge-dark.svg"><img src="./media/bridge-light.svg" width="24" height="24" alt=""></picture> | `bridge` | Интеграция с Windows и локальный IPC |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/benchmarks-dark.svg"><img src="./media/benchmarks-light.svg" width="24" height="24" alt=""></picture> | `benchmarks` | Воспроизводимые замеры |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/website-dark.svg"><img src="./media/website-light.svg" width="24" height="24" alt=""></picture> | `website` | Сайт и загрузки |
