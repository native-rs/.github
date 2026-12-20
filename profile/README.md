<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./media/org-dark.svg">
  <img src="./media/org-light.svg" alt="native. — утилиты для Windows 11 на Rust" width="100%">
</picture>

Инструменты для Windows 11. Сними фрагмент экрана, отметь важное и вернись к тому, что скопировал раньше.

## Скачать

**[Скачать Hub для Windows x64](https://github.com/native-rs/hub/releases/latest)**: в разделе **Assets** выбери обычный `Hub-Setup-…-x64.exe`, если ставишь впервые. Hub предложит приложения на выбор и проверит обновления. Вход в GitHub не нужен.

Нужен только один инструмент? Открой его выпуск в таблице ниже. Остальные приложения устанавливать не нужно.

Для ручного обновления выбирай тот же тип установщика, что и при первой установке. У выпусков с несколькими вариантами `Preview-Setup` обозначает установщик native., а не статус выпуска. Чтобы сверить SHA-256, возьми рядом с установщиком файл `.sha256`; у Shell суммы собраны в `SHA256SUMS.txt`.

## Компоненты

| | Выпуск | Для чего |
| :---: | :--- | :--- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/path-dark.svg"><img src="./media/path-light.svg" width="24" height="24" alt=""></picture> | **[Path](https://github.com/native-rs/path/releases/latest)** | Файловый менеджер |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/pack-dark.svg"><img src="./media/pack-light.svg" width="24" height="24" alt=""></picture> | **[Pack](https://github.com/native-rs/pack/releases/latest)** | Просмотр, создание и распаковка ZIP |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/flow-dark.svg"><img src="./media/flow-light.svg" width="24" height="24" alt=""></picture> | **[Flow](https://github.com/native-rs/flow/releases/latest)** | Копирование и перенос файлов, очередь операций |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/run-dark.svg"><img src="./media/run-light.svg" width="24" height="24" alt=""></picture> | **[Run](https://github.com/native-rs/run/releases/latest)** | Запуск программ и поиск |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/clip-dark.svg"><img src="./media/clip-light.svg" width="24" height="24" alt=""></picture> | **[Clip](https://github.com/native-rs/clip/releases/latest)** | История буфера обмена |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/srez-dark.svg"><img src="./media/srez-light.svg" width="24" height="24" alt=""></picture> | **[Срез](https://github.com/native-rs/srez/releases/latest)** | Снимки, разметка и запись экрана |
| | **[Peek, Find и Disk](https://github.com/native-rs/path/releases/tag/light-v0.3.7)** | Три отдельных установщика: предпросмотр файлов, поиск и карта диска. Полный Path скачивается отдельно по ссылке выше. |
| | **[Shell](https://github.com/native-rs/shell/releases/latest)** | Необязательные панель и меню запуска рядом с Проводником. Не заменяет оболочку при входе в Windows. |

Чтобы Hub мог освободить или вернуть Win+V у Clip и Win+Shift+S у Среза без перезапуска, нужен их установщик native. и разрешение в самом приложении. У обычных Setup и MSI переключатель меняет только связь с native., а не системное сочетание клавиш.

Ctrl и Shift пока в планах.

## Внешний вид компонентов

[Эталоны и кадры выпущенных версий](https://github.com/native-rs/design/blob/main/docs/released-ui.md): какой макет принят, что подтверждено у конкретного выпуска и для каких экранов пока нет снимка.

## Основа

| | Слой | Что в нём |
| :---: | :--- | :--- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/design-dark.svg"><img src="./media/design-light.svg" width="24" height="24" alt=""></picture> | `design` | Токены, правила интерфейса и айдентика |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/sdk-dark.svg"><img src="./media/sdk-light.svg" width="24" height="24" alt=""></picture> | `sdk` | Общие Rust-библиотеки и набор GPUI-компонентов |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/bridge-dark.svg"><img src="./media/bridge-light.svg" width="24" height="24" alt=""></picture> | `bridge` | Интеграция с Windows и локальный IPC |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/benchmarks-dark.svg"><img src="./media/benchmarks-light.svg" width="24" height="24" alt=""></picture> | `benchmarks` | Воспроизводимые замеры |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/website-dark.svg"><img src="./media/website-light.svg" width="24" height="24" alt=""></picture> | `website` | Сайт и загрузки |
