# Темы в Astragram (черновик)

Документ описывает, **как сейчас** устроены темы в форке и чем это отличается от stock Telegram.  
Безопасность туннеля / ключей — отдельная тема, сюда не входит.

## Цель

Для новых установок интерфейс сразу тёмный (чёрный **Night**), без светлой «голубой» темы Telegram по умолчанию.

Пользователь по-прежнему может сменить тему в **Настройки → Оформление**.

---

## Базовая модель Telegram

В `Theme.java` зашиты встроенные темы:

| Ключ | Файл asset | Тип |
|---|---|---|
| `Blue` | `bluebubbles.attheme` | светлая (в Telegram — default) |
| `Dark Blue` | `darkblue.attheme` | тёмная |
| `Arctic Blue` | … | светлая |
| `Day` | … | светлая |
| `Night` | `night.attheme` | почти чёрная |

Состояние хранится в SharedPreferences:

- `themeconfig` — акценты, `lastDayTheme`, `lastDarkTheme`, кастомные темы
- `mainconfig` / global — ключ `theme` (устаревший путь выбора)

Переключение день/ночь: `NotificationCenter.needSetDayNightTheme`, авто-ночь (`AUTO_NIGHT_*`).

Строки UI берутся через `LocaleController` + `R.string.*` — **не путать** с темами оформления.

---

## Что меняет Astragram

### 1. Default = Night

Файл: `TMessagesProj/.../ui/ActionBar/Theme.java`

После регистрации темы `Night`:

```java
// ASTRAGRAM: pure black Night theme for new installs
defaultTheme = themeInfo;
currentDayTheme = themeInfo;
```

В stock Telegram `defaultTheme` / `currentDayTheme` остаются на `Blue`.

### 2. Первый запуск без сохранённой темы

Если в prefs ещё нет выбранной темы (`applyingTheme == null`):

```java
ThemeInfo night = themesDict.get("Night");
applyingTheme = night != null ? night : defaultTheme;
```

И для новых пользователей проставляются предпочтения:

```java
if (!themeConfig.contains("lastDayTheme")) {
    themeConfig.edit()
        .putString("lastDayTheme", "Night")
        .putString("lastDarkTheme", "Night")
        .apply();
}
```

Так переключатель «день/ночь» и списки «последних» тем не откатывают на Blue.

### 3. Intro (онбординг)

Файл: `IntroActivity.java`

Кнопка солнца/луны на intro в stock переключает **Blue ↔ Night**.  
В Astragram оба имени — `Night`:

```java
String dayThemeName = "Night";
String nightThemeName = "Night";
```

На практике intro остаётся в тёмной теме (анимация иконки всё ещё есть).

### 4. Логин / брендинг

На экране номера телефона и регистрации:

- wordmark `astragram_wordmark` на **чёрном непрозрачном** фоне (`#000000`)
- без checkerboard PNG логина

Это не тема Telegram, а локальный UI-фон под бренд.

### 5. Системный night mode ресурсов

`values-night/styles.xml` — Android night resources (splash и т.п.).  
Оформление чатов всё равно ведёт `Theme.java` / `.attheme`, не только `values-night`.

---

## Поток выбора темы (пользователь)

```
Установка
   → Theme.createTheme… / init
   → нет prefs.theme → Night
   → lastDayTheme / lastDarkTheme = Night (если пусто)

Настройки → Оформление
   → ThemeActivity / ThemesHorizontalListCell
   → applyTheme / needSetDayNightTheme
   → сохранение в themeconfig + main settings
```

Если пользователь уже выбрал, например, Blue — **не форсим** Night снова (проверяется `contains("lastDayTheme")` / сохранённый `theme`).

---

## Как тестировать

1. Чистая установка (или очистка данных приложения).
2. Ожидание: тёмный UI на intro и логине.
3. **Настройки → Оформление** → сменить на Blue / Dark Blue → должно примениться.
4. Переустановка без очистки данных — тема пользователя сохраняется.
5. Intro: тап по иконке темы — не должно внезапно стать ярко-голубым «как Telegram».

---

## Известные нюансы

| Тема | Пояснение |
|---|---|
| Старые установки | Уже сохранённая тема не сбрасывается |
| `currentDayTheme = Night` | В Telegram «day» и «night» — два слота; у нас оба могут указывать на Night |
| Кастомные `.attheme` | Работают как в upstream; не ломаем |
| Облачные темы с сервера | Загружаются как в Telegram (`themes2`, remote themes) |

---

## Файлы (шпаргалка)

```
TMessagesProj/src/main/java/org/telegram/ui/ActionBar/Theme.java
TMessagesProj/src/main/java/org/telegram/ui/IntroActivity.java
TMessagesProj/src/main/java/org/telegram/ui/ThemeActivity.java          # UI выбора
TMessagesProj/src/main/java/org/telegram/ui/DefaultThemesPreviewCell.java
TMessagesProj/src/main/assets/*.attheme                                 # bundled packs
TMessagesProj/src/main/res/values-night/styles.xml
```

---

## Дальше (не в этом документе)

- [ ] Фирменный акцент Astragram (не только Night stock)
- [ ] Отдельный `.attheme` «Astragram» вместо переиспользования Night
- [ ] Согласовать splash / launcher с палитрой темы
- [ ] Безопасность и вынос секретов из APK — см. ROADMAP

*Черновик, июль 2026.*
