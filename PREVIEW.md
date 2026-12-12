# Как выпустить Preview для Windows

Версия задаётся в исходниках. После слияния в `main` GitHub Actions собирает установщик и публикует его вместе с файлом `.exe.sha256`. Тег создаётся автоматически. Выпуск получает отметку **Pre-release** и сохраняет текущий стабильный выпуск в **Latest**.

| Программа | Откуда берётся версия | Тег | Сборка |
| --- | --- | --- | --- |
| Hub | [`Cargo.toml`](https://github.com/native-rs/hub/blob/main/Cargo.toml) | `vX.Y.Z` | [Actions](https://github.com/native-rs/hub/actions/workflows/windows.yml) |
| Flow | [`Cargo.toml`](https://github.com/native-rs/flow/blob/main/Cargo.toml) | `vX.Y.Z` | [Actions](https://github.com/native-rs/flow/actions/workflows/flow.yml) |
| Clip | [`Cargo.toml`](https://github.com/native-rs/clip/blob/main/Cargo.toml) | `vX.Y.Z` | [Actions](https://github.com/native-rs/clip/actions/workflows/windows.yml) |
| Run | [`Cargo.toml`](https://github.com/native-rs/run/blob/main/Cargo.toml) | `vX.Y.Z` | [Actions](https://github.com/native-rs/run/actions/workflows/windows.yml) |
| Pack | [`Cargo.toml`](https://github.com/native-rs/pack/blob/main/Cargo.toml) | `vX.Y.Z` | [Actions](https://github.com/native-rs/pack/actions/workflows/pack.yml) |
| Срез | [`release-version`](https://github.com/native-rs/srez/blob/main/release-version) | `vX.Y.Z` | [Actions](https://github.com/native-rs/srez/actions/workflows/release.yml) |
| Path Rebuilt | [`installer/preview-version.txt`](https://github.com/native-rs/path/blob/main/installer/preview-version.txt) | `vX.Y.Z` | [Actions](https://github.com/native-rs/path/actions/workflows/windows.yml) |
| Path из Hub, Peek, Find и Disk | [`preview/Cargo.toml`](https://github.com/native-rs/path/blob/main/preview/Cargo.toml) | `light-vX.Y.Z` | [Actions](https://github.com/native-rs/path/actions/workflows/lightweight.yml) |

## Порядок выпуска

1. Укажи новую версию в формате `X.Y.Z`. Обнови связанные манифесты, ресурсы установщика и Cargo.lock. У Среза значения в `srez/Cargo.toml` и `srez-setup/Cargo.toml` должны совпадать с `release-version`.
2. Объедини изменения с `main`. Проверь в Actions сборку и шаг публикации. Для повторного запуска после сбоя открой соответствующий workflow и выбери **Run workflow → main**.
3. Проверь в Releases тег, установщик и контрольную сумму. Если версия уже выпущена, автоматизация проверит наличие файлов и сохранит опубликованный комплект. Для исправления уже вышедшего установщика подними версию.

## Комплект Hub

После публикации компонента Hub найдёт его при следующей проверке. Для этого не нужно менять исходники Hub или пересобирать его. Можно сразу проверить вручную в разделе «Обновления» по F5.

При выпуске самого Hub [скрипт сборки](https://github.com/native-rs/hub/blob/main/scripts/resolve-preview.py) подбирает актуальные совместимые Preview из публичных Releases. Он сверяет размер и SHA-256 каждого файла, обновляет индекс в рабочей копии сборки и встраивает его в Hub. В релизе Hub файл `packages.json` содержит точный состав офлайн-комплекта. Установленный Hub предложит более свежий выпуск из сети, если он уже появился.

В Hub входит лёгкая линия Path. Тег `v0.3.5` сохранён для первого комплекта. Дальше используй версию из `preview/Cargo.toml` для всего выпуска и версии из `preview/assets/*.json` для отдельных инструментов. [Порядок выпуска двух линий Path](https://github.com/native-rs/path/blob/main/PATH-LINES.md).

## Обновление установленного Hub

[Проверка обновления на Windows](https://github.com/native-rs/.github/actions/workflows/preview-upgrade.yml) запускается вручную. Она устанавливает ранний Preview, скачивает обновление через Hub 0.6.1, проверяет его SHA-256 и выполняет установку в тестовом профиле. До и после обновления Clip сохраняются снимки окна.

## Как проверить скачанный файл

Скачай установщик и его файл `.sha256` в одну папку. Пример для PowerShell в этой папке

```powershell
$file = 'Hub-Preview-Setup-0.6.2-x64.exe'
$expected = ((Get-Content -LiteralPath "$file.sha256" -Raw).Trim() -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash
if ($actual -ne $expected) { throw 'Контрольная сумма не совпадает' }
"SHA-256 совпадает"
```
