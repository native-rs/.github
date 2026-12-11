<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./media/hero-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./media/hero-light.png" />
  <img alt="native. — Clean Native компоненты Windows 11 на Rust и GPUI" src="./media/hero-light.png" width="100%" />
</picture>

<br/>

## Экосистема компонентов

Все утилиты **native.** строятся на общей визуальной системе **Clean Native Windows 11** (Mica Alt, нейтральная палитра без синего, `Segoe UI Variable`, единые иконки) поверх **Rust + GPUI** и общего системного слоя `bridge`.

| | Компонент | Что заменяет в Windows | Статус |
| :---: | :--- | :--- | :--- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/path-dark.svg" /><img src="./media/path-light.svg" width="28" height="28" alt="Path" /></picture> | **Path** | Файловый менеджер (Проводник) | В разработке |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/clip-dark.svg" /><img src="./media/clip-light.svg" width="28" height="28" alt="Clip" /></picture> | **Clip** | История буфера обмена (`Win+V`) | В разработке · прототип [Buffer](https://github.com/svlktv/buffer/releases/latest) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/run-dark.svg" /><img src="./media/run-light.svg" width="28" height="28" alt="Run" /></picture> | **Run** | Быстрый запуск и поиск (`Win+R`) | В разработке |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/ctrl-dark.svg" /><img src="./media/ctrl-light.svg" width="28" height="28" alt="Ctrl" /></picture> | **Ctrl** | Центр быстрых настроек (звук, яркость, сети) | В разработке |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/shift-dark.svg" /><img src="./media/shift-light.svg" width="28" height="28" alt="Shift" /></picture> | **Shift** | Раскладка и сетка окон | В разработке |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/flow-dark.svg" /><img src="./media/flow-light.svg" width="28" height="28" alt="Flow" /></picture> | **Flow** | Копирование, перенос и очереди файловых операций | В разработке |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/srez-dark.svg" /><img src="./media/srez-light.svg" width="28" height="28" alt="Srez" /></picture> | **Srez** | Скриншоты и аннотации | В разработке · прототип [Srez](https://github.com/svlktv/srez/releases/latest) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="./media/hub-dark.svg" /><img src="./media/hub-light.svg" width="28" height="28" alt="Hub" /></picture> | **Hub** | Единый установщик и менеджер обновлений | В разработке |

## Фундамент платформы

| Слой | Зона ответственности |
| :--- | :--- |
| **Design** | Единые токены Clean Native Windows 11 (`light` + `dark` + `Mica Alt`), спецификация `INTERFACE.md`, логотипы и SVG-иконки |
| **Bridge** | Тонкий Win32-слой: Named Pipe IPC с изоляцией по сессиям, глобальные хоткеи, трей, автозапуск, DWM Mica и single-instance |
| **SDK** | Workspace на Rust: GPUI UI-кит (`native-ui`), конфиги (`native-config`), контракты (`native-contracts`), ФС (`native-fs`), релизы (`native-release`), диагностика (`native-diagnostics`) |
| **Benchmarks** | Замеры холодного старта, памяти и задержки отклика относительно штатных компонентов Windows |
