# Astragram

Android-форк Telegram (`org.astragram.messenger`).

Репозиторий публичный: документация и описание проекта.  
Исходники клиента и инфраструктура доступа будут добавляться поэтапно.

## Документация

| Документ | Содержание |
|---|---|
| [docs/THEMES.md](docs/THEMES.md) | Как работают темы в Astragram (черновик) |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Что дальше (языки, бот, безопасность) |

## Кратко о продукте

- Мессенджер на базе Telegram Android
- Бренд: Astragram, тёмная тема **Night** по умолчанию
- Подписка Astragram Plus — через Telegram-бота (сайт не обязателен)
- Политика и оферта — в боте (`/privacy`, `/terms`)

## Сборка (для разработчиков)

Сборка идёт из ASCII-пути (например `C:\astrogram`), не из пути с кириллицей.

```bash
./gradlew :TMessagesProj_App:assembleAfatRelease
```

Package release: `org.astragram.messenger`

## Лицензия

Базовый код — Telegram Android (GPL-2.0).  
Изменения Astragram — см. коммиты и docs.
