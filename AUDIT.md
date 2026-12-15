# BagaGame Launcher 0.6.0 — технический аудит

**Дата:** 29 октября 2026  
**Репозиторий:** https://github.com/bagabeer/BagaGame-Launcher  
**Проверенная сборка:** `BagaGame-0.6.0-setup.exe`  
**SHA-256:** `6DF3D54BF46A68F226C58C15D6FFAC9B52A290D88C43A44ADBA0053037F37929`  
**Метод:** статический анализ исходников, распаковка установщика без запуска, декомпиляция `BagaGame.dll`, проверка хэшей зависимостей.

---

## Кратко для автора

Признаков вредоносного поведения, скрытой сети, телеметрии или бэкдора **не найдено**. По коду это обычный WPF-лаунчер.

Но есть несколько проблем, которые стоит исправить до следующего релиза:

1. **P1 — потеря ручных игр.** Если внешний/сетевой диск временно недоступен, запись удаляется из `library.json` навсегда.
2. **P1 — гонки при сохранении.** Нет single-instance mutex; два экземпляра могут перезаписать настройки друг друга. `Save()` при этом молча глотает ошибки.
3. **P1 — гонки в учёте времени.** Колбэки `System.Threading.Timer` могут выполняться параллельно; возможен двойной учёт.
4. **P1 — зависание UI** при добавлении игры: глубокий поиск `.exe` выполняется синхронно в UI-потоке.
5. **P1 — ложное определение процесса:** если `MainModule` недоступен, любой процесс с тем же именем считается запущенной игрой.
6. **P2 —** ошибка `StartsWith` при проверке пути, слишком агрессивный чёрный список `.exe`, отсутствие лимита на размер обложки, отмена сканирования не доходит до глубокого поиска, в релизном установщике нет проверки .NET 8.

Отдельно: релизный установщик не подписан и содержит **другой** `install_script.iss` и README, чем текущий репозиторий. Это не обязательно злой умысел, но означает, что бинарник собран не из текущего HEAD. Для доверия к релизам стоит публиковать commit hash, подпись и воспроизводимую сборку.

---

## 1. Что проверялось

- Исходники: `App.xaml.cs`, `MainWindow.xaml.cs`, `ViewModels/MainViewModel.cs`, `Services/*.cs`, `Models/*.cs`, `installer/BagaGame.iss`, README.
- Релизный установщик Inno Setup 7.0.0.3:
  - размер `4 228 217` байт;
  - подпись отсутствует;
  - распакован через `innounp` без запуска.
- Payload: `BagaGame.exe`, `BagaGame.dll`, `Wpf.Ui.dll`, `Wpf.Ui.Abstractions.dll`, README, install script.
- `BagaGame.dll` декомпилирован через ILSpy; проверены типы, методы, строковые литералы, ссылки, IL.
- `Wpf.Ui.dll` и `Wpf.Ui.Abstractions.dll` сравнены по SHA-256 с официальными NuGet-пакетами 4.3.0 — совпадают.
- Windows Defender по распакованному payload — угроз не найдено.
- OSV по `WPF-UI` 4.3.0 — известных уязвимостей нет.

Ограничение: это статический анализ. Полное поведение под нагрузкой и на разных конфигурациях Windows не проверялось.

---

## 2. Что делает приложение

- Сканирует Steam, Epic Games, GOG Galaxy и пользовательские папки.
- Добавляет игры вручную по папке или `.exe`.
- Скачивает обложки и жанры с сайта/API Steam.
- Хранит библиотеку в `%LocalAppData%\BagaGame\library.json`.
- Кэширует обложки в `%LocalAppData%\BagaGame\covers` или в выбранной папке.
- Запускает игру, сворачивается в трей и считает время по процессу.
- Не использует телеметрию, автообновление, службы, автозапуск и запись в реестр.

Сетевые запросы — только HTTPS GET на хосты Steam:

- `cdn.cloudflare.steamstatic.com`
- `shared.akamai.steamstatic.com`
- `store.steampowered.com`
- `api.steampowered.com`

`User-Agent: BagaGame/0.6.0`, таймаут 12 секунд, до трёх попыток.

**Приватность:** для не-Steam игр название игры отправляется в `store.steampowered.com/api/storesearch/?term=...` для поиска обложки. Пути, имя пользователя, железо и идентификаторы не отправляются. Но название игры может быть чувствительным — стоит добавить офлайн-режим или opt-out.

---

## 3. Находки

### P1-1. Ручная игра удаляется, если её путь временно недоступен

**Где:** `ViewModels/MainViewModel.cs:629-638`

```csharp
if (string.IsNullOrWhiteSpace(entry.InstallPath) ||
    string.IsNullOrWhiteSpace(entry.ExecutablePath) ||
    !Directory.Exists(entry.InstallPath) ||
    !File.Exists(entry.ExecutablePath))
{
    _store.RemoveManualGame(entry.Id);
    continue;
}
```

**Что происходит:** при каждом скане, в том числе при старте приложения, все ручные записи проверяются на доступность. Если внешний диск, сетевой ресурс или папка временно отключены, запись удаляется из `library.json`.

**Последствие:** пользователь отключил USB-диск, перезапустил лаунчер — игра исчезла из библиотеки навсегда. При повторном подключении диска она сама не вернётся.

**Как исправить:**

- Не удалять запись при `Directory.Exists == false` или `File.Exists == false`.
- Добавить в модель `Game` флаг `IsAvailable` (или `IsMissing`) и показывать карточку как «путь недоступен», блокируя запуск.
- Удалять ручную запись только по явной команде пользователя.

Минимальный безопасный вариант:

```csharp
var installAvailable = Directory.Exists(entry.InstallPath);
var exeAvailable = File.Exists(entry.ExecutablePath);

if (!installAvailable || !exeAvailable)
{
    // Запись сохраняем. Карточку можно показать неактивной
    // или пропустить до следующего скана, но НЕ удалять из store.
    result.Add(new Game
    {
        Id = entry.Id,
        Source = GameLibraryService.ManualSource,
        Title = entry.Title,
        InstallPath = entry.InstallPath,
        ExecutablePath = entry.ExecutablePath,
        IsAvailable = false,
    });
    continue;
}
```

Если карточку показывать не хочется, как минимум замените `RemoveManualGame` на `continue` и не prune-ьте hidden-записи для существующих `ManualGames`.

**Тест:** добавить игру с USB-диска, закрыть лаунчер, отключить диск, запустить лаунчер, подключить диск обратно — запись должна остаться.

---

### P1-2. Нет single-instance; сохранение настроек может терять данные

**Где:** `App.xaml.cs:8-22`, `Services/LibraryStore.cs:437-453`

```csharp
var tempPath = _filePath + ".tmp";
File.WriteAllText(tempPath, json);
File.Move(tempPath, _filePath, overwrite: true);
```

**Что происходит:**

- В `App.OnStartup` нет mutex, поэтому можно запустить два экземпляра.
- Оба загружают `library.json` при старте и потом перезаписывают его своими копиями.
- Временный файл всегда называется `library.json.tmp`; два процесса могут писать в один и тот же файл.
- Все исключения в `Save()` проглатываются, поэтому пользователь не узнает, что настройки не сохранились.

**Последствие:** потеря переименований, скрытых игр, ручных записей и времени игры; повреждённый JSON; «настройки не применяются» без сообщения.

**Как исправить:**

1. Добавить single-instance mutex в `App.OnStartup`:

```csharp
private Mutex? _instanceMutex;
private bool _ownsMutex;

protected override void OnStartup(StartupEventArgs e)
{
    _instanceMutex = new Mutex(false, @"Local\BagaGame.Launcher");

    try
    {
        _ownsMutex = _instanceMutex.WaitOne(0);
    }
    catch (AbandonedMutexException)
    {
        // Предыдущий процесс завершился аварийно — мьютекс всё равно наш.
        _ownsMutex = true;
    }

    if (!_ownsMutex)
    {
        _instanceMutex.Dispose();
        _instanceMutex = null;
        MessageBox.Show("BagaGame уже запущен.");
        Shutdown();
        return;
    }

    base.OnStartup(e);
    // ...
}

protected override void OnExit(ExitEventArgs e)
{
    if (_ownsMutex)
    {
        _instanceMutex?.ReleaseMutex();
    }

    _instanceMutex?.Dispose();
    base.OnExit(e);
}
```

2. Сделать сохранение атомарным и уникальным для процесса:

```csharp
private readonly object _saveLock = new();

private void Save()
{
    lock (_saveLock)
    {
        var tempPath = _filePath + "." + Guid.NewGuid().ToString("N") + ".tmp";

        try
        {
            var json = JsonSerializer.Serialize(
                _data,
                new JsonSerializerOptions { WriteIndented = true });

            File.WriteAllText(tempPath, json);

            if (File.Exists(_filePath))
            {
                File.Replace(
                    tempPath,
                    _filePath,
                    _filePath + ".bak",
                    ignoreMetadataErrors: true);
            }
            else
            {
                File.Move(tempPath, _filePath);
            }
        }
        catch (Exception ex)
        {
            try { File.Delete(tempPath); } catch { }
            // Хотя бы Debug.WriteLine / статус в UI.
            Debug.WriteLine($"BagaGame: не удалось сохранить настройки: {ex}");
        }
    }
}
```

`lock` защищает только внутри процесса. Для межпроцессной защиты нужен либо single-instance mutex, либо отдельный lock-файл с `FileShare.None`.

**Тест:** запустить два экземпляра, изменить настройки в обоих, закрыть — JSON должен остаться валидным, изменения не должны теряться незаметно.

---

### P1-3. Двойной учёт времени из-за параллельных колбэков таймера

**Где:** `Services/PlaytimeTracker.cs:56-60`, `:89-155`, `:259-301`

```csharp
_timer = new System.Threading.Timer(
    _ => Tick(),
    null,
    PollInterval,
    PollInterval);
```

**Что происходит:** `System.Threading.Timer` не ждёт завершения предыдущего колбэка. Если `Tick()` занял больше 20 секунд (например, `dispatcher.Invoke` ждёт занятый UI-поток), следующий колбэк запускается параллельно.

Далее:

- `session.LastTick` и `session.LastSeen` меняются без блокировки;
- два колбэка могут прочитать один и тот же `LastTick` и дважды добавить один интервал;
- `Dispose()` вызывает `_timer.Dispose()`, но не ждёт завершения уже выполняющегося колбэка.

**Последствие:** завышенное или потерянное время игры, гонка при выходе.

**Как исправить:**

- Не запускать новый `Tick`, пока предыдущий не завершён:

```csharp
private int _tickGate;

private void OnTimer(object? state)
{
    if (Interlocked.Exchange(ref _tickGate, 1) != 0)
    {
        return;
    }

    try
    {
        Tick();
    }
    finally
    {
        Interlocked.Exchange(ref _tickGate, 0);
    }
}
```

- Обновлять `LastTick`/`LastSeen` под `lock (_lock)`.
- В `Dispose()` остановить таймер и дождаться завершения колбэка:

```csharp
using var stopped = new ManualResetEvent(false);
_timer.Dispose(stopped);
stopped.WaitOne(TimeSpan.FromSeconds(2));
```

Важно: не делайте этот `WaitOne` на UI-потоке, если `Tick()` продолжает вызывать `dispatcher.Invoke`. Иначе возможен deadlock: UI-поток ждёт колбэк, а колбэк ждёт UI-поток. Правильнее сначала убрать синхронный `dispatcher.Invoke` из `Report` (обновлять store в фоне, а событие в UI отправлять через `BeginInvoke`), и только потом ждать таймер.

- Ещё лучше — заменить `Timer` на один async-цикл с `PeriodicTimer` и `CancellationToken`, чтобы колбэки физически не могли пересечься.

**Тест:** поставить точку останова в `Tick()` или искусственно замедлить UI-поток на 60 секунд; время не должно удвоиться.

---

### P1-4. Добавление игры зависает в UI-потоке

**Где:** `ViewModels/MainViewModel.cs:435-437`, `Services/GameLibraryService.cs:1399`, `:1030-1083`

```csharp
var game = GameLibraryService.CreateManualGame(path);
```

`CreateManualGame` для папки вызывает `FindBestExecutable(selectedPath, 8)`, который обходит до 8000 папок и 8 уровней вложенности. Всё это выполняется синхронно до первого `await`, то есть в UI-потоке.

**Последствие:** окно «не отвечает» при добавлении большой папки или папки с медленным/сетевым диском.

**Как исправить:**

```csharp
public async Task<bool> AddSingleGameAsync(string path)
{
    var game = await Task.Run(
        () => GameLibraryService.CreateManualGame(path),
        _lifetime.Token);
    // ...
}
```

Дополнительно:

- передать `CancellationToken` в `FindBestExecutable` и проверять его в цикле BFS;
- показывать прогресс/отмену для долгого поиска;
- не сканировать всю папку, если пользователь выбрал конкретный `.exe`.

**Тест:** добавить папку с 5000+ подпапок — интерфейс должен оставаться отзывчивым.

---

### P1-5. Ложное определение запущенной игры

**Где:** `Services/PlaytimeTracker.cs:224-239`

```csharp
path = process.MainModule?.FileName;
// ...
if (string.IsNullOrWhiteSpace(path) ||
    string.Equals(path, executable, StringComparison.OrdinalIgnoreCase) ||
    (!string.IsNullOrWhiteSpace(installPath) &&
     path.StartsWith(installPath, StringComparison.OrdinalIgnoreCase)))
{
    return true;
}
```

**Что происходит:**

- Если `MainModule` недоступен (игра запущена от администратора, процесс защищён), `path == null` и условие `string.IsNullOrWhiteSpace(path)` возвращает `true`. Любой процесс с тем же именем считается игрой.
- `path.StartsWith(installPath)` не проверяет границу пути: `C:\Games\Foo` совпадёт с `C:\Games\Foobar\game.exe`.
- В `catch` внутри цикла также возвращается `true` при любой ошибке доступа.

**Последствие:** время игры завышается, если рядом работает одноимённый процесс или игра лежит в соседней папке.

**Как исправить:**

- Не считать игру запущенной только по имени, если путь недоступен.
- Использовать общий помощник `IsInside(parent, child)` с проверкой разделителя.
- Дополнительно сверять `process.StartTime` с временем запуска, чтобы не поймать старый процесс.

```csharp
if (string.IsNullOrWhiteSpace(path))
{
    // Не можем проверить путь — лучше не считать время,
    // чем завысить его по одноимённому процессу.
    continue;
}

var fullPath = Path.GetFullPath(path);

if (string.Equals(fullPath, executable, StringComparison.OrdinalIgnoreCase))
{
    return true;
}

if (!string.IsNullOrWhiteSpace(installPath) &&
    IsInside(installPath, fullPath))
{
    return true;
}
```

```csharp
private static bool IsInside(string parent, string candidate)
{
    var root = Path.GetFullPath(parent)
        .TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar);

    var full = Path.GetFullPath(candidate);

    return full.StartsWith(
        root + Path.DirectorySeparatorChar,
        StringComparison.OrdinalIgnoreCase);
}
```

**Компромисс:** для игр, запущенных с повышенными правами, время может не считаться. Это лучше, чем ложный учёт; в будущем можно использовать ETW или WMI.

---

### P2-1. `ClampToScannedFolder` путает соседние папки

**Где:** `Services/GameLibraryService.cs:1012-1021`

```csharp
return resolved.StartsWith(folder, StringComparison.OrdinalIgnoreCase)
    ? resolved
    : folder;
```

**Пример:** `folder = C:\Games\Foo`, `resolved = C:\Games\Foobar\Game`. Проверка проходит, хотя это другая игра.

**Как исправить:** сравнивать с добавленным разделителем или использовать `Path.GetRelativePath`:

```csharp
var root = Path.GetFullPath(folder)
    .TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar);

var candidate = Path.GetFullPath(resolved)
    .TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar);

if (string.Equals(root, candidate, StringComparison.OrdinalIgnoreCase))
{
    return resolved;
}

return candidate.StartsWith(
    root + Path.DirectorySeparatorChar,
    StringComparison.OrdinalIgnoreCase)
    ? resolved
    : folder;
```

---

### P2-2. Чёрный список `.exe` исключает нормальные игры

**Где:** `Services/GameLibraryService.cs:56-74`, `:1086-1096`

Подстроки `crash`, `update`, `helper`, `install`, `editor`, `report` исключают, например, `CrashBandicoot.exe`, `Update...exe`, `Helper...exe`.

**Как исправить:**

- Сделать список точных имён (`unins000`, `setup`, `dxsetup`, `vcredist_x64` и т.п.).
- Либо не исключать жёстко, а штрафовать в `ScoreExecutable`, чтобы при отсутствии лучшего кандидата игра всё равно находилась.
- Добавить тесты на `Crash Bandicoot`, `Update`, `Helper`.

---

### P2-3. Нет лимита на размер и хост обложки

**Где:** `Services/GameLibraryService.cs:1891-1893`, `:364-368`, `:1978-2018`

```csharp
var bytes = await response.Content
    .ReadAsByteArrayAsync(cancellationToken);
```

Нет ограничения на размер ответа и на количество пикселей при декодировании. Ответ Steam API с `header_image` проверяется только на «абсолютный URL», без allowlist хоста.

**Последствие:** большой файл или изображение с огромными размерами может вызвать всплеск памяти/зависание. При компрометации ответа Steam — запрос на произвольный URL.

**Как исправить:**

- Ограничить размер: `Content-Length` + чтение в `MemoryStream` с лимитом (например, 10 МБ).
- Разрешать только `https` и известные хосты Steam (`*.steamstatic.com`, `store.steampowered.com`).
- Ограничить пиксели при декодировании (например, через `BitmapDecoder`/`ImageSharp` с лимитом).
- Проверять `Content-Type` (`image/jpeg`, `image/png`, `image/webp`).

---

### P2-4. Отмена сканирования не доходит до глубокого поиска

**Где:** `Services/GameLibraryService.cs:781`, `:845`, `:1030-1083`, `:887-941`

Токен проверяется между папками, но `ProbeFolder` и `FindBestExecutable` не принимают `CancellationToken`. Если глубокий BFS уже начался, отмена ждёт его завершения.

Кроме того, для каждой дочерней папки вызывается `CreateManualGame`, который снова запускает BFS до 8 уровней. На большой библиотеке это O(n²).

**Как исправить:**

- Передать `CancellationToken` в `ProbeFolder`, `CreateManualGame`, `FindBestExecutable`.
- Проверять `ThrowIfCancellationRequested()` в цикле BFS.
- В `catch` внутри `ProbeFolder` обязательно перебрасывать `OperationCanceledException`, иначе отмена будет проглочена.
- Сначала делать дешёвый поверхностный проход, глубокий BFS — только для папок, где не нашлось `.exe`.

---

### P2-5. Релизный установщик не проверяет .NET 8 Desktop Runtime

**Где:** `installer/BagaGame.iss:70-119` (есть проверка) против релизного `install_script.iss:16-19` (проверки нет).

В репозитории есть `HasDotNet8DesktopRuntime` и `InitializeSetup`, которые предлагают скачать runtime. В распакованном релизном установщике этого кода нет.

**Последствие:** пользователь без .NET 8 Desktop Runtime устанавливает программу, но она не запускается.

**Как исправить:** вернуть проверку в релизный `.iss`, добавить `.NET 8 Desktop Runtime` в зависимости или публиковать self-contained сборку.

---

### P3. Мелкие замечания

- `ViewModels/MainViewModel.cs:644-655`: при каждом скане «отремонтированная» ручная запись сохраняется отдельным `Save()`. Лучше батчить изменения и сохранять один раз.
- `Services/LibraryStore.cs:208-209`: `AddManualGame` вызывает `Unhide`, который может сделать `Save`, затем делает второй `Save`. Мелочь, но лишние записи на диск.
- `Services/GameLibraryService.cs:887-941`: `catch` в `ProbeFolder` глотает все исключения, включая потенциальную отмену. Если будете добавлять `CancellationToken`, не забудьте `catch (OperationCanceledException) { throw; }`.
- `Services/GameLibraryService.cs:1978-2018`: URL обложки из ответа Steam стоит проверять на allowlist хоста, даже если сейчас он всегда Steam.

---

## 4. Релиз и provenance

Это не про найденный вредоносный код, а про доверие к сборке.

- Установщик **не подписан**; payload тоже.
- Репозиторий новый, история короткая.
- Релизный `install_script.iss` отличается от `installer/BagaGame.iss`:
  - нет проверки .NET 8;
  - другая компрессия;
  - другое поведение после установки;
  - README в релизе — русский файл ~21 КБ, в репозитории — английский ~8,7 КБ.
- Это значит, что бинарник собран не из текущего HEAD. Проверить соответствие релиза исходникам нельзя.

При этом сам payload выглядит чистым:

- декомпилированная логика совпадает с исходниками;
- `Wpf.Ui.dll` и `Wpf.Ui.Abstractions.dll` совпадают по SHA-256 с официальным NuGet 4.3.0;
- скрытых типов, URL, P/Invoke и нативного кода нет.

**Рекомендация автору:**

1. Публиковать в release notes commit hash и tag, из которых собран установщик.
2. Добавить GitHub Actions, который собирает релиз из тега.
3. Подписывать `.exe` и `.dll` (хотя бы self-signed для начала, лучше — code signing certificate).
4. Публиковать `SHA256SUMS` рядом с установщиком.
5. Не менять installer script/README вручную после сборки — всё должно быть в репозитории.

---

## 5. Что сделано хорошо

- Нет телеметрии, аналитики и автообновления.
- Нет записи в реестр, служб, автозапуска и задач планировщика.
- Только HTTPS и только хосты Steam.
- Ограниченный параллелизм запросов (3 поиска, 3 жанра, 6 обложек).
- `HttpClient`, `Process`, `BitmapDecoder`, таймер и трей освобождаются.
- Понятная MVVM-структура и аккуратные комментарии.
- Обложки сохраняются через временный файл с `Guid`, есть проверка портретной ориентации.
- Частичная поддержка отмены сканирования.

---

## 6. План исправлений по приоритету

### Сначала — безопасность данных

1. Не удалять ручные игры при недоступном пути.
2. Добавить single-instance mutex.
3. Сделать `LibraryStore.Save` атомарным, с бэкапом и видимой ошибкой.
4. Исправить гонки `PlaytimeTracker`.

### Потом — отзывчивость и корректность

5. Вынести `CreateManualGame` в `Task.Run`, добавить `CancellationToken` в BFS.
6. Исправить `ClampToScannedFolder` и `IsRunning`.
7. Переделать чёрный список `.exe` на точные имена/скоринг.
8. Ограничить размер и хосты обложек.
9. Вернуть проверку .NET 8 в установщик.

### Потом — релизный процесс

10. Подпись, commit hash, GitHub Actions, `SHA256SUMS`.
11. Офлайн-режим/opt-out для поиска обложек и жанров.
12. Тесты на потерю данных, гонки и пути.

---

## 7. Как воспроизвести ключевые баги

### Потеря ручной игры

1. Добавить игру с USB-диска или сетевой папки.
2. Закрыть лаунчер.
3. Отключить диск/сеть.
4. Запустить лаунчер.
5. Подключить диск обратно.
6. Игра не вернулась — запись удалена.

### Гонка сохранения

1. Запустить два экземпляра `BagaGame.exe`.
2. В первом переименовать игру, во втором скрыть другую.
3. Закрыть оба.
4. Одно из изменений потеряется или `library.json` окажется невалидным.

### Двойной учёт времени

1. Запустить игру через лаунчер.
2. Заблокировать UI-поток на 60+ секунд (точка останова/тяжёлая операция).
3. Отпустить.
4. Время может увеличиться на два интервала вместо одного.

### Ложный процесс

1. Запустить игру, например `Game.exe`.
2. Запустить любой другой `Game.exe` из другой папки.
3. Трекер может посчитать второй процесс игрой.

### Путь-префикс

1. Создать `C:\Games\Foo` и `C:\Games\Foobar\Game.exe`.
2. Добавить `C:\Games\Foo` как игру.
3. Проверить, что `C:\Games\Foobar` не «приклеился» к карточке `Foo`.

---

## 8. Приложение: проверки и хэши

### Установщик

- `BagaGame-0.6.0-setup.exe`
- Размер: `4 228 217` байт
- SHA-256: `6DF3D54BF46A68F226C58C15D6FFAC9B52A290D88C43A44ADBA0053037F37929`
- Подпись: отсутствует
- Inno Setup: 7.0.0.3

### Зависимости

- `Wpf.Ui.dll` — SHA-256 совпадает с NuGet `WPF-UI` 4.3.0.
- `Wpf.Ui.Abstractions.dll` — SHA-256 совпадает с NuGet `WPF-UI.Abstractions` 4.3.0.
- OSV: известных уязвимостей для 4.3.0 нет.

### Антивирус

- Windows Defender по распакованному payload: угроз не найдено.
- Это только один движок; для релиза стоит проверять на VirusTotal.

### Сеть

Только HTTPS GET:

- `cdn.cloudflare.steamstatic.com`
- `shared.akamai.steamstatic.com`
- `store.steampowered.com`
- `api.steampowered.com`

---

## 9. Итог

Код выглядит как обычный игровой лаунчер, а не шпионское ПО. Основные риски — не вредоносное поведение, а **потеря данных, гонки, зависания и непрозрачный релизный процесс**.

Если исправить P1-пункты и наладить подписанную воспроизводимую сборку, проект станет заметно надёжнее и безопаснее.
