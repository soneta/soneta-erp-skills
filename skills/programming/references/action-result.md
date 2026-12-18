# Action result zwracany przez akcje (worker, extender, Command)

> Alternatywna nazwa tego tematu: **rezultaty workera**.

Akcje (metody worker, akcje extender, handlery Command, callbacki) zwracają **action result** — obiekt
sterujący tym, co stanie się w UI po wykonaniu logiki biznesowej. Typ zwróconego obiektu decyduje
o sposobie obsługi.

> Akcje zwracające action result tworzy się w workerze/extenderze — patrz [worker-extender.md](worker-extender.md).
> Element `Command` (`MethodName`/`OpenMethodName`) wywołujący taką akcję definiuje się po stronie
> form.xml — opisuje to skill `/soneta:form-xml`.

## Spis treści

- [Najważniejsza zasada](#najważniejsza-zasada)
- [Wartości specjalne](#wartości-specjalne) - `null`, `string`, `bool`
- [Sterowanie aktualnym formularzem](#sterowanie-aktualnym-formularzem) - close, refresh, `DetachMode` (panel obok / nowe okno)
- [Okna informacyjne i pytania do użytkownika](#okna-informacyjne-i-pytania-do-użytkownika) - MessageBox, potwierdzenia, wznowienie operacji, `PromptResult` (agent AI)
- [Otwieranie obiektów i okien](#otwieranie-obiektów-i-okien) - edycja, podgląd
- [Nawigacja po programie](#nawigacja-po-programie) - listy, foldery, URL
- [Pliki i strumienie](#pliki-i-strumienie) - pobieranie plików, podgląd
- [Raporty](#raporty) - generowanie i parametry raportów
- [Dialogi parametrów](#dialogi-parametrów) - kreatory, dialog z ContextBase
- [Operacje klienta i bezpieczeństwo](#operacje-klienta-i-bezpieczeństwo)
- [Tabela szybkiego wyboru](#tabela-szybkiego-wyboru) - mapa typ → efekt UI

## Najważniejsza zasada

**Nie wywołuj sam UI z poziomu worker/extender.** Zamiast pokazywać MessageBox, otwierać formularz
czy generować plik — **zwróć odpowiedni action result**. Framework zrobi resztę, panując nad sesją,
transakcją i wątkiem UI.

```csharp
// ŹLE - kod biznesowy nie powinien znać UI
[Action("Sprawdź")]
public void Sprawdz() {
    MessageBoxWindow.Show("Niepoprawne dane".Translate());  // <- nie tak
}

// DOBRZE - zwracamy action result
[Action("Sprawdź")]
public object Sprawdz() {
    return new MessageBoxInformation("Walidacja".Translate(), "Niepoprawne dane".Translate());
}
```

## Wartości specjalne

| Zwrócona wartość | Działanie |
|---|---|
| `null` | Brak akcji. Transakcja jest commitowana. |
| `void` (metoda bez return) | Brak akcji. |
| `Task` / `Task<T>` | Framework czeka na zakończenie i obsługuje zwróconą wartość. |
| `Exception` | Pokazuje okno błędu (`MessageBoxWindow.ShowException`). Transakcja jest commitowana (rollback w wyjątku robi się wcześniej). |

## Sterowanie aktualnym formularzem

### `FormAction` (enum)

Najprostsza forma — sama wartość enum jako action result. Handler konwertuje to
do `FormActionResult` z ustawioną akcją.

| Wartość | Działanie |
|---|---|
| `None` | Brak akcji. |
| `Save` | Zapis bez zamykania, bez potwierdzeń warningów. |
| `SaveWithConfirmation` | Zapis bez zamykania, z potwierdzeniem warningów. |
| `SaveAndClose` | Zapis i zamknięcie, bez potwierdzeń. |
| `SaveAndCloseWithConfirmation` | Zapis i zamknięcie, z potwierdzeniem warningów. |
| `Refresh` | Odczyt danych formularza z bazy. |
| `RefreshOwner` | Odświeżenie formularza-rodzica. |
| `Close` | Zamknięcie bez zapisu, bez ostrzeżeń. |

```csharp
[Action("Zatwierdź")]
public FormAction Zatwierdz() {
    Status = Status.Zatwierdzony;
    return FormAction.SaveAndClose;
}
```

### `FormActionResult`

Rozszerzona wersja `FormAction` — pozwala dodać `EditValue` (kontynuacja po zapisie), `Context`,
`CommittedHandler` (kod wywoływany po commit transakcji).

```csharp
return new FormActionResult {
    Action = FormAction.SaveAndClose,
    EditValue = nowyDokument,         // otwarcie kolejnego obiektu po zapisie
    CommittedHandler = context => null,
};
```

#### `DetachMode` — formularz w panelu obok albo w nowym oknie

`DetachMode` otwiera formularz `EditValue` od razu poza oknem wywołującym. Działa tylko w wersji HTML
(przeglądarka, SonetaDesktop); **WinForms ignoruje to ustawienie** i otwiera formularz normalnie.

| Wartość | SonetaDesktop | Przeglądarka |
|---|---|---|
| `None` (domyślnie) | formularz w oknie wywołującym | formularz w oknie wywołującym |
| `Panel` | panel obok bieżącego (podział karty) | nowa karta |
| `Window` | nowe okno | nowe okno |

- Dotyczy formularza otwieranego z **listy głównej (folderu)**. Akcja wywołana z formularza, podformularze,
  kreatory (`UseWizard`) i dialogi (`UseDialog`) otwierają się normalnie.
- Formularz działa w tej samej sesji operatora (bez ponownego logowania) i zna listę, z której go otwarto
  (Poprzedni/Następny). Zamknięcie formularza zamyka jego panel albo okno.
- Tak samo działa klik w wiersz listy głównej z Shift (`Panel`) albo Ctrl/Cmd (`Window`), także Shift+Enter
  i Ctrl/Cmd+Enter, oraz przyciski nad listą z klasą `DetachOpen` (Dodaj, Otwórz, Aktualizuj).
- Własny przycisk z `Class="DetachOpen"` (skill `/soneta:form-xml`): metoda wskazana w `MethodName` może przyjąć
  parametr typu `DetachMode` — dostaje tryb z kliknięcia (Shift/Ctrl) i przekazuje go do zwracanego
  `FormActionResult`. Nie dotyczy workerów (`MethodName` z `|` lub `:`).

```csharp
[Action("Otwórz w nowym oknie")]
public FormActionResult OtworzWOknie() => new() {
    EditValue = Kontrahent,
    DetachMode = DetachMode.Window,   // HTML: nowe okno; WinForms: zwykły formularz
};
```

## Okna informacyjne i pytania do użytkownika

### `string`

Krótki komunikat — handler konwertuje do `MessageBoxInformation` z domyślnym tytułem "Informacja".

```csharp
return "Operacja zakończona pomyślnie".Translate();
```

### `MessageBoxInformation`

Pełna kontrola nad okienkiem dialogowym. Przyciski (OK / Anuluj / Tak / Nie) pojawiają się
automatycznie na podstawie ustawionych handlerów (`OKHandler`, `CancelHandler`, `YesHandler`,
`NoHandler`). Handler każdego przycisku jest typu `Func<object>` — **może zwrócić kolejny action result**,
który zostanie obsłużony rekurencyjnie (mechanizm `DelayedHandler`).

| Property | Znaczenie |
|---|---|
| `Caption` | Tytuł okna (NULL = standardowy zależny od `Type`). |
| `Text` / `TextMarkdown` | Treść (czysty tekst lub markdown). |
| `Type` | `Information` / `Warning` / `Error` — kolorystyka. |
| `OKHandler` / `CancelHandler` / `YesHandler` / `NoHandler` | Akcje po wybraniu przycisku. |
| `IsSecondDefault` | `Enter` wywołuje drugą akcję (No/Cancel zamiast Yes/OK). |
| `IsCancelVisible` | Dodaje przycisk Anuluj bez osobnego handlera — anulowanie kończy operację. |

```csharp
return new MessageBoxInformation("Potwierdzenie".Translate(), "Czy na pewno usunąć?".Translate()) {
    Type = MessageBoxInformationType.Warning,
    YesHandler = () => {
        Usun();
        return FormAction.RefreshOwner;
    },
    NoHandler = () => null,
};
```

#### Wzorzec: zatrzymanie operacji pytaniem i wznowienie

Handler przycisku wykonuje brakujący krok (np. uzupełnia konfigurację) i zwraca rezultat, który
uruchamia operację od nowa:

```csharp
return new MessageBoxInformation("Brak ustawienia".Translate(), "Uzupełnić i kontynuować?".Translate()) {
    IsCancelVisible = true,
    OKHandler = () => {
        using (var cfg = login.CreateSession(readOnly: false, config: true, name: "Uzupełnienie")) {
            using (var t = cfg.Logout(editMode: true)) { UzupelnijUstawienie(cfg); t.Commit(); }
            cfg.Save();
        }
        return new MojaOperacja(definicjaGuid).Uruchom();   // wznowienie
    },
};
```

- Zmiany konfiguracji rób we własnej sesji konfiguracyjnej (`config: true`) z `Save()`.
- Rezultat wznawiający wskazuje obiekty identyfikatorem (`Guid`), nie wierszem z sesji
  wywołującej — po wznowieniu dane są czytane na nowo.
- Chroń się przed pętlą: gdy krok uzupełniający się nie powiódł, rzuć wyjątek zamiast zwracać
  rezultat, który zada to samo pytanie.

### `PromptResult` — odpowiedź agenta AI

Czynność może zlecić zadanie agentowi AI i obsłużyć jego odpowiedź w kodzie:

```csharp
return new PromptResult(prompt) {
    AgentGuid = agentGuid,
    ResultHandler = r => {
        Zapisz(r.Result);   // zwykle Markdown
        return null;        // albo kolejny rezultat, np. MessageBoxInformation
    },
};
```

- Program uruchamia agenta; to, co zwróci `ResultHandler`, jest wynikiem czynności.
- Agent serwerowy działa w przeglądarce i w ramce, ale wymaga skonfigurowanego dostawcy API
  i włączonych funkcji AI serwera. Agent lokalny (Claude Code itp.) działa tylko w aplikacji
  klienckiej Soneta Frame. Czynność pokazuj, gdy dostępny jest któryś z nich.
- Prompt z danymi kolekcji (proces, historia) buduj w kodzie — szablon `AiPrompt` nie przechodzi
  po kolekcjach.
- Odpowiedź agenta to treść niezaufana: pokazując ją jako HTML, konwertuj Markdown bez
  przepuszczania surowego HTML.
=======
> **⚠️ Długa operacja w handlerze przycisku a pasek postępu.** Handler (`YesHandler` itd.) wykonuje
> się **poza** akcją workera — `ActionMode.Progress` akcji go nie obejmuje (WinForms zamyka okno
> postępu przed pokazaniem message boxa), a WinForms nie ma
> ambientnego listenera `TraceInfo`, więc zgłoszenia postępu z handlera nigdzie nie trafiają
> (klient przeglądarkowy słucha zawsze — tam postęp działa). Długą operację za potwierdzeniem
> buduje się inaczej: **dialog parametrów przed akcją** — worker dziedziczy po `ContextBase`
> i ma `[Context] public Potwierdzenie Parametry` (klasa `ContextBase`, może mieć własny
> pageform po `DataType="...Worker+Potwierdzenie,Assembly"`); platforma otwiera dialog (OK/Anuluj)
> **przed** wykonaniem akcji, więc praca biegnie wewnątrz akcji, pod oknem postępu
> (`ActionMode.Progress` albo `SilentStartProgress` — okno od pierwszego zgłoszenia `TraceInfo`).
> Przycisk „Anuluj" okna postępu rzuca `CancelException` z najbliższego wywołania `TraceInfo` —
> wyjątek jest wyciszany w UI (`CancelException.IsHidden`), a transakcje robią rollback.

## Otwieranie obiektów i okien

### Zwrócenie `Row` lub dowolnego `object`

Domyślny handler otwiera obiekt w nowym formularzu
(`ObjectWindow` w HTML). Działa to dla każdego typu nieobsługiwanego przez specyficzne handlery — w tym
`GuidedRow`, kreatorów, dialogów.

```csharp
[Action("Otwórz kontrahenta")]
public Kontrahent OtworzKontrahenta() => Wystawca;
```

#### Wzorzec: utworzenie obiektu i otwarcie go jako „szkic"

Zwrócenie **świeżo utworzonego** wiersza (stan `Added`, po `transaction.CommitUI()`, **bez**
`Save()`) otwiera jego formularz jako szkic do uzupełnienia — z komunikatem „Rekord jest w trakcie
dodawania"; użytkownik dokańcza edycję i sam zapisuje (zweryfikowane na żywej aplikacji):

```csharp
[Action("Nowe zgłoszenie")]
public Zgloszenie UtworzZgloszenie() {
    var session = Kontrahent.Session;
    Zgloszenie z;
    using (var transaction = session.Logout(editMode: true)) {
        z = new Zgloszenie();
        session.GetSerwis().Zgloszenia.AddRow(z);
        z.Kontrahent = Kontrahent;
        transaction.CommitUI();        // akcja UI — CommitUI(), NIE Commit(); bez Save()
    }
    return z;                          // stan Added → formularz otwiera się jako szkic
}
```

## Nawigacja po programie

### `NavigationResult`

Przejście do innego folderu danych lub bazy. Działa jak kliknięcie w drzewie folderów.

| Property | Znaczenie |
|---|---|
| `Address` | Ścieżka folderu (np. `"Handel/Sprzedaż/Faktury sprzedaży"`) lub `/<DB>/<ścieżka>` dla innej bazy. |
| `Context` | Kontekst (filtry) folderu. |
| `Target` | `Self` / `NewWindow` / `NewTab`. |
| `KeepCurrentCredentials` | Logowanie do innej bazy aktualnymi danymi (JWT). |
| `KeepSessionLiving` | Przeniesienie żywej sesji do folderu docelowego (`Self` only). |
| `KeepCurrentViewInHistory` | Aktualny widok zostaje w historii nawigacji. |

Najważniejsze ścieżki do folderów aplikacji znajdują się w skill `/soneta-mcp-ui/common-folders.md`.

```csharp
return new NavigationResult("Handel/Sprzedaż/Faktury sprzedaży") {
    Target = NavigationTarget.NewTab
};
```

### `HyperlinkResult`

Otwarcie URL w przeglądarce.

```csharp
return new HyperlinkResult {
    Address = "https://soneta.pl",
    Target = NavigationTarget.NewWindow,
};
```

### `CommandMenu`

Menu poleceń wyświetlone użytkownikowi (drop-down z opcjami). Po wybraniu wykonuje się akcja
przypisana do polecenia.

### `LoginParameters`

Wymusza przelogowanie (np. po zmianie operatora). Framework wywołuje `LoginService.Relogin`.

## Pliki i strumienie

### `NamedStream`

Pojedynczy plik do pobrania przez przeglądarkę lub ramkę SonetaFrame.

```csharp
return new NamedStream("raport.pdf", () => GenerujPdfStream());
```

### `NamedStream[]`

Tablica plików → spakowane jako ZIP (`Pliki_yyyyMMddHHmmssfff.zip`) i pobrane jako jeden plik lub zapisywane pojedynczo 
przez ramkę SonetaFrame.

### `StorageFileEditor`

Edycja pliku przechowywanego w storage bazy danych (XML, DOCX, REPX, itp.)

## Raporty

### `ReportResult`

Główny action result raportu — uruchamia mechanizm wydruków. Działa w **trzech trybach**:

1. **Tryb interaktywny (menu)** — bez `TemplateFileName`, framework otwiera okno raportu i ewentualne
   okno parametrów (`UseReportMenu == true`). Stosować, gdy chcemy pokazać użytkownikowi listę
   dostępnych wzorców dla danego typu/ViewInfo.
2. **Tryb automatyczny (z kodu)** — z `TemplateFileName`, bez UI raportu. Wzorzec wskazany jawnie,
   wydruk od razu generowany. Można dodać `OutputHandler` do przejęcia strumienia wynikowego.
3. **Tryb serwisowy (bez rezultatu)** — przez `IReportService.GenerateReport / GenerateReportStr /
   PrintReport`. Stosować w testach, taskach tła i kodzie nie-UI.

#### Najważniejsze property

| Property | Znaczenie |
|---|---|
| `TemplateFileName` | Nazwa lub ścieżka wzorca (`.repx`, `.repx.cs`, `.aspx`, `.dotx`) lub XML z ustawieniami wydruku. Ustawienie wyklucza `ReportName`. |
| `TemplateFileSource` | `AspxSource.Local` (plik na dysku) / `Storage` (konfiguracja w bazie — pliki w `XtraReports/...`). |
| `ReportName` | Nazwa raportu z menu (tryb interaktywny). Wyklucza `TemplateFileName`. |
| `DataType` | Typ danych — `typeof(Towar)` (jeden obiekt), `typeof(Towary)` (cały View), `typeof(Towar[])` (zaznaczone wiersze). Steruje też ładowaniem listy dostępnych wydruków. |
| `ViewInfo` | ViewInfo źródłowego widoku (np. dla raportów listy z customowym ViewInfo). |
| `ViewNames` | Nazwy widoków, w których wyszukać raport po nazwie. |
| `Rows` | `IEnumerable` z wierszami źródłowymi (zamiast pobierania z `Context`). **Nie działa** w trybie menu. |
| `Context` | Kontekst raportu — źródło parametrów (`Context.Set(params)`), zaznaczeń, kultury. |
| `OutputFormat` | `HTML` (domyślnie) / `PDF` / `TXT`. |
| `Target` | `File` / `Preview` / `Printer`. Z `OutputHandler` traktowany jak `File`. |
| `PrinterName` | Drukarka dla `Target = Printer`. |
| `CultureInfo` | Język wydruku (nadpisuje kulturę sesji — patrz `DxReport_Generator_Dx_Zakup_English_ReportResult`). |
| `AskForParameters` | `false` = wydruk bez pytania o parametry (wymaga ustawionych parametrów w `Context`). |
| `Sign` / `VisibleSignature` / `Encrypt` | Podpis certyfikatem i hasło PDF (tylko tryb interaktywny w wersji desktop). |
| `OutputHandler` | `Func<Stream, object>` — przejmuje wygenerowany strumień, jego wynik staje się rezultatem akcji. Tylko z `TemplateFileName`. |
| `ParametersHandler` | `Action<Type, Context>` wywoływany przed pytaniem o parametry — sposób na zainicjowanie obiektów parametrów (oddzielnie dla każdego typu). |
| `Caption` | Tytuł okna. |

#### Wzorzec: wydruk z akcji (worker / extender)

```csharp
[Action("Drukuj fakturę")]
public object DrukujFV() {
    Context.Set(new SprzedazSnippet.MyParametryWydruku(Context));
    return new ReportResult {
        TemplateFileName = "Sprzedaz.repx",
        DataType = typeof(DokumentHandlowy),
        Context = Context,
        AskForParameters = false,
    };
}
```

#### Wzorzec: wydruk z testu / taska (bez UI)

```csharp
var rs = Session.GetRequiredService<IReportService>();

Context.Set(new SprzedazSnippet.MyParametryWydruku(Context));

var rr = new ReportResult {
    TemplateFileName = "Sprzedaz.repx",
    DataType = typeof(DokumentHandlowy),
    Context = Context,
    AskForParameters = false,
};

string html = rs.GenerateReportStr(rr);             // HTML jako string
// lub
using var stream = rs.GenerateReport(rr);           // strumień (PDF / inny)
// lub
rs.PrintReport(rr, archive: true, archivePath: "C:\\Archive");
```

#### Wzorzec: wzorzec ze storage (XtraReports/Wzorce użytkownika)

```csharp
var rr = new ReportResult {
    TemplateFileName = "XtraReports/Wzorce użytkownika/EmptyReport.repx.cs",
    TemplateFileSource = AspxSource.Storage,
    Context = Context,
    AskForParameters = false,
};
```

#### Wzorzec: zaznaczone wiersze + custom params

```csharp
Context.Set(towary);                         // tablica zaznaczonych Row
Context.Set(new CennikViewInfo.CennikParams(Context));

var rr = new ReportResult {
    DataType = typeof(Towar[]),               // l.mn. = zaznaczone
    TemplateFileName = "...",
    TemplateFileSource = AspxSource.Storage,
    Context = Context,
    OutputFormat = ReportFormats.TXT,
    AskForParameters = false,
};
```

#### Wzorzec: jeden obiekt + powiązane konteksty

```csharp
var fvNewSession = Session.Get(fv);
Context.Set(fvNewSession);                    // single
Context.Set(new[] { fvNewSession });          // jako tablica (dla DataType = Towar[])
Context.Set(new SprzedazSnippet.MyParametryWydruku(Context));

var rr = new ReportResult {
    TemplateFileName = "Sprzedaz.repx",
    DataType = typeof(DokumentHandlowy),
    Context = Context,
    AskForParameters = false,
};
```

#### Wzorzec: wymuszenie języka wydruku

```csharp
var rr = new ReportResult {
    TemplateFileName = "Zakup.repx",
    DataType = typeof(DokumentHandlowy),
    Context = Context,
    OutputFormat = ReportFormats.TXT,
    CultureInfo = CoreTools.CultureEN,
    AskForParameters = false,
};
```

#### Sprawdzenie wymaganych typów parametrów

Przykład uzupełnia context standardowymi wartościami parametrów potrzebnymi dla raportu. 

```csharp
Type[] paramTypes = rs.GetParameterTypes("Sprzedaz.repx", Context);
foreach (Type t in paramTypes) {
    Context.Set(Activator.CreateInstance(t, Context));
}
```

#### Deprecated property

- `TemplateType` → używać `TemplateFileName`.
- `Format` (`ReportResultFormat`) → używać `OutputFormat` (`ReportFormats`).
- `Preview` → używać `Target = ReportTargets.Preview`.
- `SilentProgress` → używać `!AskForParameters`.

### `ReportOrganizerResult`

Menedżer raportów (lista raportów dla tabeli/widoku) — okno zarządzania zestawem raportów dla
podanego typu danych.

### `ReportEditorResult`

Otwarcie edytora raportu (DOTX, DX) — w zależności od `Format` wybierany jest odpowiedni handler.

### `PdfResult`

Pojedynczy PDF (do podglądu, druku lub pobrania) sterowany przez `Action`:
`Preview` / `Print` / `Save` / `OpenInBrowser`.

### `PdfResult[]`

Tablica PDF — handler (`PdfsResultHandler`) wysyła wszystkie na drukarkę przez `IPrintingService`.

### `DotxReportPrintResult`, `TextReportPrintResult`, `DxReportPrintResult`

Specjalizowane action result wydruku / podglądu konkretnych formatów (DOTX edytor, raport tekstowy,
DevExpress).

## Dialogi parametrów

### `QueryContextInformation`

Otwiera okno z parametrami uzupełniającymi `Context` przed wywołaniem właściwej operacji. To samo
okno pojawia się przed niektórymi czynnościami z menu lub przed raportami. Po `OK` wywoływany jest
handler, który dostaje uzupełnione obiekty parametrów jako argumenty. Po `Cancel` — `CancelHandler`.

#### Mechanizm

1. Akcja zwraca `QueryContextInformation` z handlerem typu `Func<Tn, object>`.
2. Framework patrzy na typy parametrów handlera (`T1`, `T2`, ...).
3. Dla każdego typu sprawdza, czy `Context` zawiera już instancję — jeśli **tak**, pomija
   pytanie i od razu wywołuje handler.
4. Jeśli czegoś brakuje, otwiera okno parametrów (renderowane przez `QueryContextRenderer`).
5. Po `OK` wywołuje handler z parametrami pobranymi z `Context`.
6. Wartość zwrócona z handlera staje się **kolejnym action result** (rekurencyjnie obsługiwana).

#### Jak wygląda okno — to samo dla `[Context] Parametry` workera

Okno przed akcją workera z parametrem `[Context]` typu `ContextBase` **jest** oknem
`QueryContextInformation`. Nie ma osobnego,
„lżejszego” typu okna. Renderer okna wstawia treść do stałego szkieletu z paskiem OK/Anuluj (inny w web, inny w WinForms),
a o wyglądzie decyduje tylko to, co wstawia:

| Typ parametrów | Co trafia do okna |
|---|---|
| **bez** pageform | automatyczne `Field` dla każdej widocznej property, w `Group` z podpisem z `[Category]`; property `string` to **pole edycyjne**, nie etykieta |
| **z** pageform (`DataType=…+Parametry`) | dzieci `<Page>` wyjęte ze strony; gdy nie ma wśród nich `<Group>`, trafiają do `Group` z `CaptionHtml` strony, gdy jest — do `Stack`. `Width`/`Height` strony stają się **minimalnym** rozmiarem okna (`minWidth`/`minHeight`), bez nich okno dopasowuje się do treści |

`DataFormStyle(DefaultWidth/DefaultHeight)` ustawia tu tylko minimum, `UseDialog` nic nie zmienia.
`[DefaultForm("X.form.xml")]` czyta wyłącznie Workflow i konwerter w Core.UI — renderer
parametrów go ignoruje. Etykieta wielowierszowa o wysokości zależnej od tekstu:
kontener z `RenderMethodName` liczący `Height` w kodzie (skill `/soneta:form-xml`, sekcja Label).

> **⚠️ Przyciski okna parametrów są sztywne: `OK` + `Anuluj`.** Dotyczy też okna przed akcją workera
> z `[Context] Parametry`. Nie ma API, które zmienia podpis albo dodaje przycisk akceptacji
> (np. „Zatwierdź” / „Wyślij do decyzji”). Nie mają takiej właściwości ani `QueryContextInformation`,
> ani `ActionAttribute`, ani `DataFormStyleAttribute`.
> - WinForms i web mają przyciski `OK` i `Anuluj` na stałe; jedyny dodatkowy przycisk to wewnętrzne
>   „Ustaw jako domyślne” w WinForms.
> - Obejście przyciskiem `<Command>` w pageformie parametrów, który zwraca `FormAction.SaveAndClose`,
>   **nie zamyka okna** — obsługa tego rezultatu zakłada pełny formularz obiektu, a okno parametrów nim nie jest.
> - `IApprovable` na klasie parametrów nic nie daje: okno parametrów go nie rozpoznaje.
> - `IApprovable.ButtonCaption` zmienia podpis tylko na **pełnym** formularzu obiektu i tylko przy
>   `Transaction is Session && IsAllowed`. Daje **jeden** przycisk z własnym podpisem. Drugi przycisk ma
>   podpis stały: web „Zapisz i zamknij”, WinForms „Zapisz”.
> - Dialog `UseDialog` ma na stałe „OK”/„Anuluj” albo samo „Zamknij” przy `OnlyClose`
>  . Do tego klienci zachowują się różnie
>   przy obiekcie `IApprovable`: w WinForms „OK” może zatwierdzać, w web „OK” zamyka z akceptacją, ale bez `OnApprove`.
>
> Wybór sposobu wykonania robi się więc polem w oknie, np. enumem „Sposób”, przy zwykłym `OK`.
> Własne przyciski wymagają zmiany platformy w obu klientach.

#### Tworzenie — fabryki `Create`

```csharp
// Jeden typ parametrów
QueryContextInformation.Create<Params>(p => DoWork(p));

// Kilka typów (do 6)
QueryContextInformation.Create<Params1, Params2>((p1, p2) => DoWork(p1, p2));

// Context + parametry (Context można dostać jako pierwszy parametr)
QueryContextInformation.Create<Context, Params>((cx, p) => DoWork(cx, p));

// Bez handlera — sama informacja "wypełnij te typy w kontekście"
QueryContextInformation.CreateForTypes(typeof(Params1), typeof(Params2));

// Z dowolnego Delegate
QueryContextInformation.CreateFromHandler(myDelegate);
```

#### Klasa parametrów

Typowo dziedziczy z `ContextBase` (przyjmuje `Context` w konstruktorze, ma `OnChanged()` do
odświeżania), używa atrybutów Soneta i `System.ComponentModel`:

```csharp
[Caption("Parametry wydruku")]
class MyParams(Context context) : ContextBase(context) {

    [Category("Daty")]                      // grupowanie wizualne
    [Caption("Data od")]
    [Priority(1)]                           // kolejność w grupie
    [Accessor(AutoChange=true)]
    public Date DataOd { get; set; }

    [Category("Daty")]
    [Caption("Zakres")]
    [Priority(3)]
    [Accessor(AutoChange=true)]
    public FromTo Okres { get; set; }

    [Category("Informacje")]
    [Caption("Opis")]
    [Required]
    [Accessor(AutoChange=true)]
    public string Info { get; set; }

    [Hidden]                                // ukrycie pola
    public int Internal { get; set; }
}
```

Renderer:

- grupuje pola po `[Category]` (`GroupContainer` z `CaptionHtml = nazwa kategorii`),
- sortuje wewnątrz grupy po `[Priority]` (rosnąco),
- pomija pola z `[Hidden]` / `[Browsable(false)]`,
- `[Accessor(AutoChange=true)]` zadba o automatycznie wywołanie `Session.InvokeChanged()` na `set`.
- może renderować tę samą kategorię wielokrotnie, jeśli pola są przeplatane innymi.

#### Wzorzec: zapytanie o parametr w workerze

```csharp
[Action("Zmień podstawę zwolnienia")]
public object Zmien() {
    return QueryContextInformation.Create<Params>(p => {
        using var t = Towar.Session.Logout(true);
        Towar.PodstawaZwolnienia = p.Podstawa;
        t.Commit();
        return null;
    });
}
```

#### Wzorzec: łańcuch dialogów (wynik handlera = kolejny `QueryContextInformation`)

```csharp
[Action("Dwuetapowy dialog")]
public object Wieloetapowo() {
    return QueryContextInformation.Create<Params1>(p1 =>
        QueryContextInformation.Create<Params2>(p2 => {
            using var t = Session.Logout(true);
            // wykorzystaj p1 i p2
            t.Commit();
            return null;
        })
    );
}
```

#### Wzorzec: dialog wewnątrz `FormActionResult.CommittedHandler`

```csharp
return new FormActionResult {
    EditValue = new SecondTestObject { Context = Context },
    UseDialog = true,
    CommittingHandler = cx => FormAction.Close,
    CommittedHandler = cx => QueryContextInformation.Create<Params>(p => {
        using var t = Towar.Session.Logout(true);
        Towar.PodstawaZwolnienia = p.Podstawa;
        t.Commit();
        return Towar;        // otworzy formularz dla Towar po pytaniu
    })
};
```

#### Wzorzec: dialog z `MessageBoxInformation` jako wynikiem

```csharp
public object Pokaz() {
    return QueryContextInformation.Create((MessageParams p) =>
        new MessageBoxInformation {
            Caption = "Test".Translate(),
            Text = p.Message,
            Type = p.IsWarning
                ? MessageBoxInformationType.Warning
                : MessageBoxInformationType.Information
        });
}
```

#### Wzorzec: dialog z plikami (`NamedStream[]`)

`QueryContextInformation` obsługuje też typy z plikami — w klasie parametrów `NamedStream` lub
`NamedStream[]` z `GetListXxx()` zwracającym `FileDialogInfo`:

```csharp
class NsArgs : ContextBase {
    public NsArgs(Context cx) : base(cx) {}

    public NamedStream[] Streams { get; set; }

    public FileDialogInfo GetListStreams()
        => new FileDialogInfo { InitialDirectory = "x:\\" }
            .AddTxtFilter()
            .AddXmlFilter();
}

// użycie:
return QueryContextInformation.Create((NsArgs ns) => ns.Streams[0].FileName);
```

#### Property obiektu

| Property | Znaczenie |
|---|---|
| `Context` | Kontekst, na którym pracuje okno. Standardowo `null` → użyty zostanie kontekst wywołania. |
| `Caption` | Tytuł okna. |
| `Data` | Dane przekazane do konstruktora (rzadko używane bezpośrednio). |
| `Types` | Tablica typów do uzupełnienia w kontekście — gdy używamy `CreateForTypes`. |
| `AcceptHandler` | `Func<object>` bez parametrów. Alias na handler ustawiony przez `Create<>`. |
| `CancelHandler` | `Func<object>` — wynik traktowany jak kolejny action result. |
| `ResultHandler` | `Func<object, object>` — postprocessing wartości zwróconej z handlera. |
| `ObjectConstructor` | `ConstructorInfo` do tworzenia obiektu wynikowego (zaawansowane). |
| `GetHandler()` | Zwraca `Delegate` przekazany do `Create<>` (dla refleksji w testach). |
| `SetCaption(c)` / `SetCancelHandler(h)` | Fluent setter. |

#### `TryInvoke(Context)`

Pozwala uniknąć okna, gdy parametry **są już** w kontekście:

```csharp
// 1) gdy w kontekście brakuje Params - zwraca self (otwarcie okna)
object r = QueryContextInformation
    .Create<Params>(MyAction)
    .TryInvoke(cx);
// r is QueryContextInformation == true

// 2) gdy Params jest w kontekście - wywołuje handler natychmiast
cx.Set(new Params(cx) { ... });
object r = QueryContextInformation
    .Create<Params>(MyAction)
    .TryInvoke(cx);
// r == wynik MyAction
```

#### Walidacja typu propertysów

Pola z atrybutem `[Context<T>(nameof(T.Prop))]` muszą przyjmować wartość `T.Prop` — liczy się typ
wartości w czasie wykonania, nie zadeklarowany typ property ([context.md](context.md#tworzenie-obiektów)).
Niezgodność → `Context.InvalidValueException` przy wywołaniu
`ContextInvoker.CreateObject<>()`.

### `StartActionInformation`

Wewnętrzny action result — uruchomienie akcji w nowym kontekście (używany przez framework
do delegowania wykonania workera). Rzadko zwracany ręcznie.

## Operacje klienta i bezpieczeństwo

### `ClientActionResult`

Wywołanie operacji w aplikacji klienckiej **SonetaFrame** (desktop wrapper). Działa tylko gdy
`BusTools.DeviceType.IsBrowserApp()`. Pozwala wykonać akcję po stronie klienta (otwarcie pliku
lokalnego, integracja z systemem operacyjnym) i opcjonalnie odebrać odpowiedź przez `ResponseHandler`.

Domyślnie akcja **wstrzymuje pracę operatora**, aż aplikacja odpowie — przy krótkich akcjach
(wybór pliku, zoom) niezauważalnie. Akcja długa (zewnętrzne narzędzie, praca agenta AI) →
`new ClientActionResult { RunInBackground = true, … }` (właściwość `init`): operator pracuje dalej, a `ResponseHandler` wykona się po odpowiedzi.

- `ResponseHandler` akcji w tle działa później, w osobnym żądaniu — okno wywołujące mogło zostać
  zamknięte (wtedy odpowiedź przepada), a dane zmienione przez operatora.
- Akcję w tle można uruchomić ponownie, zanim skończy się poprzednia — obsłuż to w aplikacji
  klienckiej (np. odrzuć drugie wywołanie z komunikatem).

### `MfaRequest` / `MfaSourceBase`

2FA (Multi-Factor Authentication) — uruchamia okno weryfikacji tożsamości użytkownika. Handler
deleguje do serwisu `IMfaHandleResolver`. Stosować dla akcji wymagających dodatkowego potwierdzenia.

### `ClipboardStream`

Operacja na schowku przeglądarki (kopiowanie do / odczyt z).

## Tabela szybkiego wyboru

| Co chcę zrobić | Co zwrócić |
|---|---|
| Pokazać komunikat | `string` lub `MessageBoxInformation` |
| Pokazać błąd | `Exception` (throw) lub `MessageBoxInformation` (Type = Error) |
| Zapisać/zamknąć formularz | `FormAction.Save*` / `FormAction.Close` |
| Otworzyć formularz w panelu obok / nowym oknie (HTML) | `FormActionResult { EditValue, DetachMode }` |
| Zadać pytanie tak/nie | `MessageBoxInformation` z `YesHandler`/`NoHandler` |
| Zapytać i wznowić operację | `MessageBoxInformation`, handler zwraca rezultat operacji |
| Zlecić zadanie agentowi AI | `PromptResult` z `ResultHandler` |
| Otworzyć obiekt do edycji | sam obiekt (`Row` lub inny) |
| Otworzyć inny folder | `NavigationResult` |
| Otworzyć stronę WWW | `HyperlinkResult` |
| Pobrać plik | `NamedStream` |
| Pobrać archiwum plików | `NamedStream[]` |
| Wydruk PDF | `PdfResult` lub `PdfResult[]` |
| Raport | `ReportResult` |
| Zapytać o parametry | `QueryContextInformation` |
| Nic nie robić | `null` / `void` |

