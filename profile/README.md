<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="media/hero-light.png">
    <img src="media/hero-light.png" alt="native. - быстрые утилиты для Windows на Rust" width="100%">
  </picture>
</p>

**native.** собирает повседневные утилиты Windows в одну быструю экосистему на Rust и GPUI: единый визуальный язык, мгновенный отклик по хоткею и минимум нагрузки в фоне.

## Доступно сейчас

<table>
  <tr>
    <td width="52" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="media/icon-srez-dark.svg">
        <img src="media/icon-srez-light.svg" width="36" height="36" alt="Срез">
      </picture>
    </td>
    <td>
      <strong>Срез</strong><br>
      Снимки области, разметка и запись экрана в одном быстром оверлее.
    </td>
    <td align="right" width="160">
      <a href="https://github.com/svlktv/srez/releases/latest"><strong>Скачать релиз →</strong></a>
    </td>
  </tr>
  <tr>
    <td width="52" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="media/icon-clip-dark.svg">
        <img src="media/icon-clip-light.svg" width="36" height="36" alt="Буфер">
      </picture>
    </td>
    <td>
      <strong>Буфер</strong><br>
      Локальная история буфера обмена по <code>Win + V</code> с поиском и вставкой в один клик.
    </td>
    <td align="right" width="160">
      <a href="https://github.com/svlktv/buffer/releases/latest"><strong>Скачать релиз →</strong></a>
    </td>
  </tr>
</table>

## Компоненты

| Компонент | Задача | Хоткей / точка входа | Статус |
| --- | --- | --- | --- |
| [**Srez**](https://github.com/native-rs/srez) | Снимки, разметка и запись экрана | `PrintScreen` | переезд в native. |
| [**Clip**](https://github.com/native-rs/clip) | История скопированного, продолжение Буфера | `Win + V` | в разработке |
| [**Path**](https://github.com/native-rs/path) | Быстрый файловый менеджер без фризов | `Win + E` | в разработке |
| [**Flow**](https://github.com/native-rs/flow) | Очереди переноса файлов и разбор конфликтов | из Path / Shell | в разработке |
| [**Shift**](https://github.com/native-rs/shift) | Раскладка окон по сетке на рабочем столе | `Win + стрелки` | в разработке |
| [**Ctrl**](https://github.com/native-rs/ctrl) | Быстрая панель системных настроек и устройств | трей / хоткей | в разработке |
| [**Run**](https://github.com/native-rs/run) | Командная палитра для запуска приложений и действий | `Alt + Space` | в разработке |
| [**Hub**](https://github.com/native-rs/hub) | Единая установка, обновления и настройка семейства | центр native. | в разработке |

## Основа экосистемы

Все утилиты строятся на общих библиотеках и единой дизайн-системе, чтобы не дублировать системный код и держать один уровень скорости.

| Репозиторий | Роль |
| --- | --- |
| [**design**](https://github.com/native-rs/design) | Токены светлой и темной темы, типографика, правила clean native интерфейсов |
| [**bridge**](https://github.com/native-rs/bridge) | Связь с Windows (DWM, Mica, хоткеи, трей) и локальный IPC между утилитами |
| [**sdk**](https://github.com/native-rs/sdk) | Общие Rust-крейты: UI-слой на GPUI, конфиги, контракты, файловые примитивы, релизы |
| [**benchmarks**](https://github.com/native-rs/benchmarks) | Повторяемые замеры холодного старта, отклика и памяти против штатных утилит Windows |
| [**website**](https://github.com/native-rs/website) | Каталог утилит, документация и прямые загрузки |

<details>
<summary>English</summary>

<br>

**native.** is an open-source family of fast Windows utilities written in Rust and GPUI, sharing one clean native design system and a lightweight background bridge.

Currently available: [Srez](https://github.com/svlktv/srez/releases/latest) (screenshots, annotations, and screen recording) and [Buffer](https://github.com/svlktv/buffer/releases/latest) (searchable local clipboard history; its next generation inside native. is **Clip**).

</details>
