# BagaGame: локализация по ключам, а не по зашитым строкам

**Коротко:** UI-строки сейчас зашиты в C#/XAML. Предлагаю вынести их в JSON-каталоги `Locales/ru.json` и `Locales/en.json`, в коде и XAML использовать только ключи, а в `library.json` хранить только выбранный язык. Это даст переключение языка без пересборки и не смешает переводы с пользовательскими данными.

> **EN summary:** BagaGame is a C#/WPF (.NET 8) app. UI strings are currently hardcoded in C# and XAML. Proposal: key-based localization with JSON catalogs (`Locales/ru.json`, `Locales/en.json`), only `Language` stored in `library.json`, stable enums/keys for data (game source, genres), and runtime language switching without rebuilding.

---

## 1. Текущее состояние

Проект написан на **C# / WPF / .NET 8**, UI-разметка — **XAML**. Установщик — Inno Setup (Pascal Script), вспомогательные скрипты — PowerShell.

Сейчас в коде есть русские UI-строки:

```csharp
StatusText = "Сканирование…";
```

```csharp
public const string FolderSource = "Папка";
public const string ManualSource = "Вручную";
```

```csharp
return $"{hours} ч";
```

```csharp
return $"Наиграно: {hours} ч {minutes} мин";
```

В XAML тоже есть текст:

```xml
<TextBlock Text="Сканировать" />
```

При этом README на английском, а интерфейс — на русском. Для международной аудитории это выглядит несогласованно.

Проблема не только в тексте. Некоторые **данные** тоже локализованы:

- `Game.Source` хранит `"Папка"` / `"Вручную"`;
- `SourceCounts` использует русские названия как ключи;
- жанры сохраняются в `library.json` как `"Экшн"`, `"Стратегии"` и т.п.;
- `Game.Details`, `PlaytimeText`, `PlaytimeTooltip` формируют русский текст внутри модели.

Если просто перевести XAML, при переключении языка эти значения останутся русскими, а логика сравнения `game.Source == "Вручную"` сломается.

---

## 2. Предлагаемая схема

```text
library.json          — пользовательские настройки, только "Language": "ru"
Locales/ru.json       — русские строки
Locales/en.json       — английские строки
```

В C# и XAML — только ключи:

```csharp
StatusText = Loc[LocKeys.StatusScanning];
```

```xml
<TextBlock Text="{Binding [main.scan],
                  Source={x:Static loc:LocalizationService.Instance}}" />
```

В `library.json`:

```json
{
  "Language": "en"
}
```

`library.json` не должен содержать переводы: он может быть повреждён, сброшен, отредактирован или синхронизирован отдельно от приложения. Локализация — это read-only ресурсы, версионируемые вместе с программой.

---

## 3. Почему JSON, а не `.resx`

| | JSON | `.resx` |
|---|---|---|
| Горячая правка без пересборки | Да | Нет |
| Переводы от сообщества | Удобно | Сложнее |
| Проверка ключей при компиляции | Нет | Да |
| Нативная поддержка WPF | Через сервис | Да |
| Склонения/плюрализация | Гибко | Вручную |
| Новые зависимости | Нет, `System.Text.Json` уже есть | Нет |

Для BagaGame JSON удобнее: приложение уже использует `System.Text.Json`, язык можно менять без перезапуска, а переводы могут присылать сообщество. Если нужна максимальная compile-time надёжность и только RU/EN — можно использовать `.resx` с обёрткой для смены языка. Но схема ключей останется той же.

---

## 4. Реализация

### 4.1. Файлы

```text
Locales/
  ru.json
  en.json
```

`Locales/ru.json`:

```json
{
  "app.title": "BagaGame",
  "main.scan": "Сканировать",
  "main.add_game": "Добавить игру",
  "status.scanning": "Сканирование…",
  "status.games_found": "Найдено игр: {0}",
  "status.scan_cancelled": "Сканирование отменено",
  "scan.empty": "Ничего не найдено. Установите Steam, Epic Games или GOG Galaxy либо добавьте папку с играми.",
  "source.steam": "Steam",
  "source.epic": "Epic Games",
  "source.gog": "GOG Galaxy",
  "source.folder": "Папка",
  "source.manual": "Вручную",
  "playtime.hours": "{0} ч",
  "playtime.minutes": "{0} мин",
  "playtime.tooltip": "Наиграно: {0} ч {1} мин"
}
```

`Locales/en.json`:

```json
{
  "app.title": "BagaGame",
  "main.scan": "Scan",
  "main.add_game": "Add game",
  "status.scanning": "Scanning…",
  "status.games_found": "Games found: {0}",
  "status.scan_cancelled": "Scan cancelled",
  "scan.empty": "Nothing found. Install Steam, Epic Games or GOG Galaxy, or add a game folder.",
  "source.steam": "Steam",
  "source.epic": "Epic Games",
  "source.gog": "GOG Galaxy",
  "source.folder": "Folder",
  "source.manual": "Manual",
  "playtime.hours": "{0} h",
  "playtime.minutes": "{0} min",
  "playtime.tooltip": "Played: {0} h {1} min"
}
```

В `.csproj`:

```xml
<ItemGroup>
  <Content Include="Locales\*.json">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </Content>
</ItemGroup>
```

Для single-file publish лучше встроить JSON как `EmbeddedResource` и читать через `Assembly.GetManifestResourceStream`, иначе файлы могут не попасть в публикацию.

### 4.2. Ключи-константы

Чтобы не было «магических строк»:

```csharp
public static class LocKeys
{
    public const string AppTitle = "app.title";
    public const string MainScan = "main.scan";
    public const string MainAddGame = "main.add_game";
    public const string StatusScanning = "status.scanning";
    public const string StatusGamesFound = "status.games_found";
    public const string StatusScanCancelled = "status.scan_cancelled";
    public const string ScanEmpty = "scan.empty";
    public const string SourceSteam = "source.steam";
    public const string SourceEpic = "source.epic";
    public const string SourceGog = "source.gog";
    public const string SourceFolder = "source.folder";
    public const string SourceManual = "source.manual";
    public const string PlaytimeHours = "playtime.hours";
    public const string PlaytimeMinutes = "playtime.minutes";
    public const string PlaytimeTooltip = "playtime.tooltip";
}
```

В XAML ключ всё равно остаётся строкой, но в C# используется константа.

### 4.3. Сервис локализации

```csharp
public sealed class LocalizationService : INotifyPropertyChanged
{
    public static LocalizationService Instance { get; } = new();

    private Dictionary<string, string> _strings = new(StringComparer.Ordinal);

    public string this[string key] =>
        _strings.TryGetValue(key, out var value) ? value : key;

    public string Language { get; private set; } = "ru";

    public event PropertyChangedEventHandler? PropertyChanged;
    public event EventHandler? LanguageChanged;

    public void SetLanguage(string language)
    {
        var fallback = Load("ru");
        var selected = Load(language);

        // Недостающие ключи в переводе берём из русского.
        foreach (var pair in selected)
        {
            fallback[pair.Key] = pair.Value;
        }

        _strings = fallback;
        Language = language;

        CultureInfo.CurrentCulture = CultureInfo.GetCultureInfo(language);
        CultureInfo.CurrentUICulture = CultureInfo.GetCultureInfo(language);

        LanguageChanged?.Invoke(this, EventArgs.Empty);
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs("Item[]"));
    }

    public string Format(string key, params object[] args)
    {
        try
        {
            return string.Format(CultureInfo.CurrentCulture, this[key], args);
        }
        catch (FormatException)
        {
            return this[key];
        }
    }

    private static Dictionary<string, string> Load(string language)
    {
        var path = Path.Combine(
            AppContext.BaseDirectory,
            "Locales",
            $"{language}.json");

        if (!File.Exists(path))
        {
            return new Dictionary<string, string>(StringComparer.Ordinal);
        }

        var json = File.ReadAllText(path);
        return JsonSerializer.Deserialize<Dictionary<string, string>>(json)
               ?? new Dictionary<string, string>(StringComparer.Ordinal);
    }
}
```

`PropertyChanged("Item[]")` сообщает WPF, что изменился индексатор, и все привязки `[key]` перечитываются.

### 4.4. Язык в настройках

В `LibraryData`:

```csharp
public string Language { get; set; } = "ru";
```

В `LibraryStore`:

```csharp
public string Language
{
    get => string.IsNullOrWhiteSpace(_data.Language) ? "ru" : _data.Language;
    set
    {
        if (string.Equals(_data.Language, value, StringComparison.Ordinal))
        {
            return;
        }

        _data.Language = value;
        Save();
    }
}
```

В `App.OnStartup`:

```csharp
LocalizationService.Instance.SetLanguage(store.Language);
```

При переключении:

```csharp
store.Language = "en";
LocalizationService.Instance.SetLanguage("en");
```

### 4.5. XAML

```xml
xmlns:loc="clr-namespace:BagaGame.Services"

<TextBlock Text="{Binding [main.scan],
                  Source={x:Static loc:LocalizationService.Instance}}" />
```

Если не нравится `Binding` с индексатором, можно сделать markup extension:

```csharp
public sealed class LocExtension : MarkupExtension
{
    public string Key { get; set; } = string.Empty;

    public override object ProvideValue(IServiceProvider serviceProvider)
    {
        var binding = new Binding($"[{Key}]")
        {
            Source = LocalizationService.Instance,
        };

        return binding.ProvideValue(serviceProvider);
    }
}
```

```xml
<TextBlock Text="{loc:Loc main.scan}" />
```

---

## 5. Важно: данные не должны быть локализованы

Это ключевой момент. Нельзя хранить `"Папка"` или `"Экшн"` как данные.

### Источник игры

Плохо:

```csharp
public string Source { get; init; } = "Папка";
```

Хорошо:

```csharp
public enum GameSource
{
    Steam,
    Epic,
    Gog,
    Folder,
    Manual,
}
```

```csharp
public GameSource Source { get; init; }
```

```csharp
public string SourceLabel => Source switch
{
    GameSource.Steam => Loc[LocKeys.SourceSteam],
    GameSource.Epic => Loc[LocKeys.SourceEpic],
    GameSource.Gog => Loc[LocKeys.SourceGog],
    GameSource.Folder => Loc[LocKeys.SourceFolder],
    GameSource.Manual => Loc[LocKeys.SourceManual],
    _ => Source.ToString(),
};
```

`ScanOutcome.SourceCounts` тоже должен быть `IReadOnlyDictionary<GameSource, int>`.

### Жанры

Плохо:

```csharp
_data.Genres[game.Id] = "Экшн";
```

Хорошо:

```csharp
_data.Genres[game.Id] = "action";
```

В UI:

```csharp
Loc[$"genre.{genreKey}"]
```

### Время игры

Плохо:

```csharp
return $"{hours} ч";
```

Хорошо:

```csharp
return Loc.Format(LocKeys.PlaytimeHours, hours);
```

### `Details` и тултипы

`Game.Details` сейчас склеивает `Source` и путь. Лучше:

```csharp
public string Details => string.IsNullOrWhiteSpace(InstallPath)
    ? SourceLabel
    : $"{SourceLabel} · {InstallPath}";
```

И добавить:

```csharp
public void RefreshLocalization()
{
    OnPropertyChanged(nameof(SourceLabel));
    OnPropertyChanged(nameof(Details));
    OnPropertyChanged(nameof(PlaytimeText));
    OnPropertyChanged(nameof(PlaytimeTooltip));
}
```

При смене языка:

```csharp
LocalizationService.Instance.LanguageChanged += (_, _) =>
{
    OnPropertyChanged(string.Empty);
    ApplyGroups();

    foreach (var game in Games)
    {
        game.RefreshLocalization();
    }
};
```

Иначе карточки останутся на старом языке до перезапуска.

---

## 6. План миграции

Не нужно переводить всё сразу. Порядок:

1. **Инфраструктура:** `LocalizationService`, `Locales/ru.json`, `Locales/en.json`, `Language` в `LibraryStore`, загрузка в `App.OnStartup`.
2. **Главное окно:** заголовки, кнопки, статусы, тултипы.
3. **Диалоги:** добавление, удаление, ошибки.
4. **Модель:** `GameSource`, жанры, `Details`, `PlaytimeText`.
5. **Сканер:** `SourceCounts`, `BuildScanInfo`.
6. **Остальные строки:** трей, настройки, контекстное меню.

После каждого этапа — сборка и проверка, что нет пропущенных ключей.

### Критерии готовности

- В `.cs` и `.xaml` нет русских UI-литералов, кроме комментариев и тестовых данных.
- `ru.json` и `en.json` содержат одинаковый набор ключей.
- При отсутствии ключа показывается fallback, а не пустая строка.
- Переключение языка обновляет открытое окно без перезапуска.
- `library.json` содержит только `Language`, но не переводы.
- `Game.Source` и жанры хранятся как стабильные ключи/enum.

### Проверка в CI

```powershell
# Пример: найти русские строки в C#/XAML
Select-String -Path *.cs,*.xaml -Pattern '[А-Яа-я]'
```

Это не идеальная проверка (комментарии тоже попадут), но помогает заметить забытые литералы.

---

## 7. Склонения

Для русского нужно три формы. В JSON:

```json
{
  "games.count.one": "{0} игра",
  "games.count.few": "{0} игры",
  "games.count.many": "{0} игр"
}
```

Helper:

```csharp
public string Plural(string prefix, int count)
{
    var form = count % 100 is >= 11 and <= 14
        ? "many"
        : count % 10 switch
        {
            1 => "one",
            2 or 3 or 4 => "few",
            _ => "many",
        };

    return Format($"{prefix}.{form}", count);
}
```

Для английского достаточно `one`/`many`.

---

## 8. README

Язык интерфейса и язык README — разные вещи. Можно оставить `README.md` на английском и добавить `README.ru.md` со ссылкой сверху. Это не требует изменения кода, но помогает международной аудитории.

---

## 9. Что это даст

- Новый язык добавляется одним JSON-файлом.
- Перевод можно поправить без пересборки.
- В коде не остаётся русских UI-литералов.
- Логика перестаёт зависеть от отображаемого текста.
- `library.json` остаётся чистыми пользовательскими данными.
- Появляется база для сообщества переводчиков.

Если владелец согласен, могу подготовить PR: сначала инфраструктура и главное окно, затем остальные строки.
