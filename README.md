# Fleshgram client

Патч для форка Telegram Android + автосборка APK на GitHub (без компьютера).

## Что нужно до сборки

1. Работающий relay на Render и бот на телефоне (см. инструкции к ним).
2. (Необязательно для теста) свои `api_id` и `api_hash`. Без них берутся ключи по умолчанию из исходников Telegram: для личной проверки годятся, но вход может сорваться с ошибкой `API_ID_PUBLISHED_FLOOD`, а для публикации нужны свои:
   1. Открой https://my.telegram.org и войди по номеру телефона (придёт код в Telegram).
   2. **API development tools** -> **Create new application**.
   3. Название и короткое имя любые (например `Fleshgram` / `fleshgram`), платформа Android.
   4. Скопируй **App api_id** (число) и **App api_hash** (32 символа).
   `api_hash` никому не показывай.

## Настройка репозитория

Залей содержимое папки в GitHub (вместе со скрытой `.github`).
Repo -> **Settings -> Secrets and variables -> Actions**:

| Где | Имя | Значение |
|---|---|---|
| Variables | `RELAY_URL` | `https://имя.onrender.com` (без `/api`) |
| Secrets (необязательно) | `TG_API_ID` | число api_id |
| Secrets (необязательно) | `TG_API_HASH` | строка api_hash |

## Сборка

1. Вкладка **Actions -> Build Fleshgram APK -> Run workflow**.
2. Через 20-40 минут открой завершённый запуск, внизу **Artifacts -> fleshgram-apk**.
3. Скачай zip, достань APK, установи (разреши установку из неизвестных источников).

APK ставится рядом с обычным Telegram (пакет `org.telegram.messenger.beta`) и собран под arm64.

## Использование

- Значки показываются только пока бот на телефоне и relay на связи.
- Настройки Fleshgram: меню настроек клиента. Вход по коду из бота (`/login`), там же смена цвета значка.
- Выдача значка: `/give <id> verified|admin|developer` в боте.

## Ограничения

- Push-уведомления в такой сборке не придут: Firebase настроен под официальный Telegram.
- Подпись у APK тестовая, из репозитория Telegram: для личной установки, не для магазинов.
- Если сборка упала: открой красный шаг в Actions, скопируй последние ~30 строк ошибки. Секреты не присылай.

## Что внутри

- `fleshgram-android.patch` - правки клиента.
- `.github/workflows/build.yml` - скачивает Telegram нужной версии (зафиксирован коммит), накладывает патч, подставляет `RELAY_URL`, `api_id`, `api_hash`, собирает debug APK.
