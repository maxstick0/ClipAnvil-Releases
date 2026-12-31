# ClipAnvil — Releases

Публичный репозиторий релизов **ClipAnvil** (Windows). Здесь лежат только собранная программа и манифест автообновления; исходный код — в приватном репозитории.

## Скачать

- Последний выпуск: [Releases](../../releases/latest) → `ClipAnvilBETA.exe`
- Манифест автообновления (для клиентов): [`update_manifest.json`](update_manifest.json)

## Автообновление

Приложение ClipAnvil BETA само проверяет `https://raw.githubusercontent.com/maxstick0/ClipAnvil-Releases/main/update_manifest.json` (не чаще раза в сутки и по кнопке «Проверить обновления» в «Настройках»).

Манифест:

```json
{
  "version": "8.0.5",
  "version_code": 80005,
  "channel": "beta",
  "download_url": "https://github.com/maxstick0/ClipAnvil-Releases/releases/download/v8.0.5/ClipAnvilBETA.exe",
  "sha256": "<sha256 exe>",
  "size_bytes": 169115858,
  "min_supported_version": "8.0.0",
  "published_at": "2026-12-31T15:30:00+03:00",
  "changelog": [{"version": "8.0.5", "date": "2026-12-31", "added": [], "improved": [], "fixed": []}]
}
```

- Каналы: `stable` — только стабильные выпуски; `beta` — стабильные + бета (раньше новые функции).
- `min_supported_version` выше вашей версии → обновление обязательное.
- Скачанный файл проверяется по размеру (`size_bytes`) и SHA-256; при ошибке установки выполняется автоматический откат на прежнюю версию.
- Пользовательские данные (`%APPDATA%\ClipAnvil`: настройки, модели, история, проекты) при обновлении не затрагиваются.

## Проверка

```powershell
curl.exe -sI https://raw.githubusercontent.com/maxstick0/ClipAnvil-Releases/main/update_manifest.json
Get-FileHash .\ClipAnvilBETA.exe -Algorithm SHA256
```
