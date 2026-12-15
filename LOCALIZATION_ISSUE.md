# Локализация BagaGame: ключи вместо зашитых строк

Привет! Отдельно от аудита — предложение по локализации.

Сейчас UI-строки зашиты в C# и XAML:

```csharp
StatusText = "Сканирование…";
public const string FolderSource = "Папка";
```

```csharp
return $"{hours} ч";
```

При этом README на английском. Для международной аудитории интерфейс хочется переключать без пересборки.

## Что предлагаю

Разделить данные и переводы:

```text
library.json          — только настройки, включая "Language": "ru"
Locales/ru.json       — русские строки
Locales/en.json       — английские строки
```

В коде и XAML — только ключи:

```csharp
StatusText = Loc[LocKeys.StatusScanning];
```

```xml
<TextBlock Text="{Binding [main.scan],
                  Source={x:Static loc:LocalizationService.Instance}}" />
```

`LocalizationService` читает JSON, отдаёт строку по ключу, кидает `PropertyChanged("Item[]")` при смене языка. Язык хранится в `LibraryStore.Language`.

## Важно: не локализовать данные

Сейчас `Game.Source` хранит `"Папка"` / `"Вручную"`, а жанры сохраняются как `"Экшн"`. Если просто перевести XAML, при смене языка эти значения останутся русскими, а сравнения вроде `game.Source == "Вручную"` сломаются.

Правильно:

- `GameSource` — enum (`Steam`, `Epic`, `Gog`, `Folder`, `Manual`);
- жанры — стабильные ключи (`"action"`, `"strategy"`), перевод только при отображении;
- `SourceCounts` — `Dictionary<GameSource, int>`;
- `PlaytimeText`, `Details`, `Tooltip` — через `Loc.Format(...)`.

## План

1. `LocalizationService`, `Locales/ru.json`, `Locales/en.json`, `Language` в настройках.
2. Главное окно, статусы, тултипы.
3. Диалоги и ошибки.
4. `GameSource`, жанры, `Details`, `PlaytimeText`.
5. Остальные строки.
6. Тест/CI: наборы ключей в `ru.json` и `en.json` совпадают; в `.cs`/`.xaml` нет русских UI-литералов.

Полный вариант с кодом, JSON-примерами и планом миграции — в `LOCALIZATION.md` (приложен отдельно или по ссылке).

Если подход подходит, могу подготовить PR: сначала инфраструктура и главное окно, потом остальное.
