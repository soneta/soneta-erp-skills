# ViewInfo — definicja widoku listy (folder)

`ViewInfo` to klasa konfiguracyjna folderu/listy widocznego w drzewku Soneta. Definiuje co i jak jest w nim wyświetlane: który zasób UI (`viewform.xml`) załadować, jaką tabelę i z jakim filtrem otworzyć, jakie parametry filtru udostępnić użytkownikowi oraz jakie reguły dostępu/widoczności zastosować.

ViewInfo to **kod UI** (patrz "Kod biznesowy vs UI" w głównym `SKILL.md`).

Skill `soneta:form-xml` opisuje pełną składnię plików `viewform.xml`/`pageform.xml` (elementy `DataForm`, `Flow`, 
`Grid`, `Field`, `Appearance`, `GroupBy`, atrybuty `EditValue`, `Visibility`, `IsReadOnly`, `Condition` itd.). Sięgaj do niego za każdym razem, gdy edytujesz lub generujesz XML formularza — bez tej wiedzy łatwo wygenerować nieprawidłowe znaczniki.

## Spis treści

- [Rejestracja folderu — atrybut `FolderView`](#rejestracja-folderu--atrybut-folderview)
  - [Foldery dynamiczne — podfoldery budowane z danych](#foldery-dynamiczne--podfoldery-budowane-z-danych)
- [Anatomia klasy ViewInfo](#anatomia-klasy-viewinfo)
- [Eventy — gdzie zaszywać logikę](#eventy--gdzie-zaszywać-logikę)
  - [Alternatywa: nadpisanie `OnXxx` zamiast podpinania eventu](#alternatywa-nadpisanie-onxxx-zamiast-podpinania-eventu)
  - [Usuwanie z listy — `BeforeRemove`, `CanDeleteRow`, `GetCanDelete`](#usuwanie-z-listy--beforeremove-candeleterow-getcandelete)
  - [Kanoniczna para `InitContext` + `CreateView`](#kanoniczna-para-initcontext--createview)
- [Klasa parametrów (`Params` / `WParams` / lub inna nazwa)](#klasa-parametrów-params--wparams--lub-inna-nazwa)
- [Filtrowanie View — paleta narzędzi](#filtrowanie-view--paleta-narzędzi)
  - [Filtrowanie po cechach (Features)](#filtrowanie-po-cechach-features)
- [ViewInfo inline — jako property](#viewinfo-inline--jako-property-lista-osadzona-na-oknieformularzu)
  - [Własna pozycja w menu „Dodaj” listy na formularzu](#własna-pozycja-w-menu-dodaj-listy-na-formularzu)
- [Powiązanie z `viewform.xml`](#powiązanie-z-viewformxml)
- [Pełny przykład minimalny](#pełny-przykład-minimalny)
- [Pułapki i dobre praktyki](#pułapki-i-dobre-praktyki)

---

## Rejestracja folderu — atrybut `FolderView`

Klasa `ViewInfo` jest podpinana do drzewka folderów przez atrybut assemblowy `[assembly: FolderView(...)]`. To 
jedyne miejsce, gdzie deklarujesz ścieżkę w menu, ikonę i typ ViewInfo:

```csharp
[assembly: FolderView("CRM/Kontrahenci", 
    TableName = "Kontrahent",
    Priority = 10,
    ViewType = typeof(Soneta.CRM.UI.KontrahenciViewInfo),
    Description = "Kartoteka kontrahentów z danymi handlowymi i kontaktowymi.",
    IconName = "dom_osoba")]
```

Najważniejsze parametry:

| Parametr | Znaczenie |
|---|---|
| `path` (pierwszy arg) | Ścieżka w drzewku — segmenty oddzielone `/`. Liście są folderami klikalnymi. |
| `TableName` | Nazwa tabeli ORM, do której domyślnie odnosi się folder. |
| `ViewType` | Typ klasy `ViewInfo` ładowanej dla tego folderu. |
| `Priority` | Kolejność w obrębie rodzica (niższe wyświetlane wcześniej). |
| `GroupIndex` | Grupa wizualna w obrębie poziomu. |
| `IconName` | Nazwa zasobu ikony. |
| `Description` | Tooltip / opis folderu. |

Najważniejsze foldery `path` programu Soneta można znaleźć w skill /soneta-mcp-ui/common-folders.md. 

### Folder obiektu (`ObjectType` + `ObjectPages`) — widoczność

`ObjectPage` (jedna zakładka) jest skrótem `ObjectPages` (lista zakładek otwieranych dla obiektu folderu).

- Folder z `ObjectType` i `ObjectPage` pokazuje się tylko wtedy, gdy co najmniej jedna jego strona
  (pageform) jest widoczna dla użytkownika.
- Dla użytkownika pulpitu (web user) strona musi mieć w `DataForm` atrybut `Contexts` z warunkiem
  licencji, np. `Contexts="License.PLN"` (`/soneta:form-xml`). Bez niego strona jest ukryta, a z nią
  cały folder: nie ma go w menu, a wejście po adresie wraca do folderu nadrzędnego.
- Objaw w testach: `NoFolderViewsException` („Brak praw dostępu do folderu programu”) przy nawigacji
  do folderu, mimo nadanego prawa w roli.

Checklista nowego folderu w pulpicie:
- [ ] prawo do folderu w roli pulpitu (rola systemowa → rekord roli; inne role → konwersja),
- [ ] `Contexts` z licencją na pageform,
- [ ] licencja w `Contexts` atrybutu folderu.

### Foldery dynamiczne — podfoldery budowane z danych

Gdy podfoldery mają wynikać z danych (np. folder na każdą linię biznesową, kategorię, definicję),
zarejestruj **własną podklasę** `FolderViewAttribute` i nadpisz `GetChildren` — zwraca ona
podfoldery jako nowe instancje atrybutów, tworzone w locie. Tak działają m.in. foldery
kategorii kontrahenta w CRM i wielopoziomowe foldery pulpitów BI.

```csharp
[assembly: LinieFolderView("Moduł", IconName = "wykres", Priority = 10)]

public class LinieFolderViewAttribute(string path) : FolderViewAttribute(path) {

    // Domyślnie GetChildren = statyczne podfoldery z [assembly: FolderView("Moduł/...")]
    protected internal override IEnumerable<FolderViewAttribute> GetChildren(Context cx)
        => base.GetChildren(cx).Concat(
            Module.GetInstance(cx.Login.ConfigSession).Linie.WgSymbolu.Cast<Linia>()
                .Select(l => new LiniaFolderViewAttribute(this, l)));
}

public class LiniaListaFolderViewAttribute : FolderViewAttribute {
    // ... ctor: base(rodzic.FullPath + "/Lista"), TableName, ViewType, zapamiętany Guid linii ...

    protected internal override void PrepareContext(Context cx) {
        base.PrepareContext(cx);
        cx.Set(new FolderLinii(liniaGuid));   // znacznik, NIE wiersz — patrz pułapka niżej
    }
}
```

- **Modyfikator override zależy od `InternalsVisibleTo`.** Bazowe metody są `protected internal`.
  Z assembly, które `Soneta.Business` widzi przez `InternalsVisibleTo` (np. moduły w repo
  platformy), override musi być `protected internal override` — samo `protected` daje CS0507.
  Z dodatku zewnętrznego odwrotnie: `protected override` (tak jest w CRM).
- **Odświeżanie drzewa jest automatyczne** — platforma pyta o dzieci ponownie, gdy zmieni się
  `GetChildrenVersion(cx)` (domyślnie `Database.SavingCacheCounter`, czyli po każdym zapisie).
- **Dane do listy przez `PrepareContext`, nie przez parsowanie ścieżki.** CRM odczytuje kategorię
  z `UILocation.FolderPath` — działa, ale pęka przy zmianie nazwy. Lepiej włożyć do kontekstu
  identyfikator w `PrepareContext`.
- ⚠ **`PrepareContext` bywa wołane na kontekście BEZ sesji** — m.in. przy klonowaniu kontekstu folderu, zanim powstanie sesja
  listy. `cx.Session` jest wtedy `null` i odczyt wiersza kończy się `NullReferenceException` przy
  wejściu na listę. Wkładaj do kontekstu sam identyfikator (Guid/ID w małym rekordzie), a wiersz
  odczytuj dopiero w `ViewInfo` (`InitContext`/`CreateView`), w sesji listy.
- **Nie trzymaj w atrybucie wierszy** — atrybut żyje dłużej niż sesja, z której go odczytano;
  zapamiętaj Guid.
- **Prawa:** każdy folder jest źródłem praw o nazwie = `FullPath`. Żeby dynamiczne foldery nie
  mnożyły pozycji w drzewie uprawnień, zaimplementuj jawnie `IIdentAttribute` i deleguj do
  rodzica.
- Ukośnik `/` w nazwie z danych rozbija ścieżkę na dwa poziomy — zablokuj go albo zamień.

---

## Anatomia klasy ViewInfo

ViewInfo można używać do definiowania:

* widoku danych w folderach programu
* list na formularzach, gdy lista ma rozbudowaną logikę obsługi i filtrowania

ViewInfo to `System.ComponentModel.Component` — działa we wzorcu inicjalizacji w konstruktorze. Minimalny szkielet:

```csharp
public class FakturyViewInfo : ViewInfo {

    public FakturyViewInfo() {
        ResourceName = "Faktury";
        AllowNewInPlace = false;

        CreateView  += FakturyViewInfo_CreateView;
        InitContext += FakturyViewInfo_InitContext;
    }

    // ... handlery eventów, klasa Params, metody pomocnicze ...
}
```

Właściwości najczęściej ustawiane w konstruktorze:

| Property | Znaczenie                                                                                                                                                                   |
|---|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ResourceName` | Identyfikator zasobu UI — z niego wyliczana jest nazwa pliku `*.viewform.xml`. Domyślnie używana jest nazwa tabeli z `FolderView`. Można podać kilka zasobów oddzielonych przecinkami (próbowane po kolei). |
| `NewRowTable` | Nazwa tabeli, do której trafiają nowo dodawane wiersze (komenda *Dodaj*).                                                                                                   |
| `NewRows` | Tablica `NewRowAttribute[]` — wiele wariantów nowego wiersza (rozwijane menu *Dodaj*).                                                                                      |
| `AllowNewInPlace` | `true` (domyślnie) — pozwala dodawać wiersze wprost w gridzie, w przypadku użycia ViewInfo na formularzach. Ustaw `false`, gdy wymagane jest otwarcie formularza.           |
| `ReadOnly` | Wymusza `view.AllowNew = view.AllowRemove = false` w `CreateView`. Używane tylko na ViewInfo na formularzach.                                                               |
| `GhostField` | Nazwa "kolumny widmowej" — wykorzysytywane gdy lista zawiera inne obiekty niż otwierane na formularzu z listy.                                                              |
| `OpeningPageName` | Nazwa pliku `*.pageform.xml` otwieranego po kliknięciu wiersza (zastępuje przestarzałe `OpeningPageType`).                                                                  |
| `MakeConfigSession` | `ThreeStateBoolean.Default/Tak/Nie` — czy sesja folderu ma być konfiguracyjna. Używane tylko na ViewInfo na formularzach.                                                                                             |

`ResourceName = "Faktury"` → program szuka pliku `Faktury.viewform.xml` w lokalizacjach zasobów modułu.

---

## Eventy — gdzie zaszywać logikę

Logikę ViewInfo wprowadzasz przez handlery eventów dziedziczonych z `Soneta.Business.ViewInfo`. Podpinaj je w konstruktorze. Najczęściej używane:

| Event | Sygnatura argumentów | Po co                                                                                                                                                                                                                                   |
|---|---|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `CreateView` | `CreateViewEventArgs` (`View`, `DataSource`, `Session`, `Context`) | Budowa głównego `View`: filtry, `Condition`, `AddExpression`, `FilterCondition`, `AllowNew/Update/Remove`.                                                                                                                              |
| `InitContext` | `ContextEventArgs` (`Context`, `FolderView`) | Wstrzyknięcie do kontekstu obiektu `Params`/`WParams` lub innych oraz helperów. Wywoływane **przed** `CreateView`.                                                                                                                      |
| `InitAllRowsContext` | jw. | Wariant "Wszystkie wiersze" — wyzeruj filtry do wartości "Razem"/"Wszystkie". Używany do mechanizmów globalnego wyszukiwania. Wtedy zbudowany View użyty jest przez "Global Search" programu i musi zwrócić wszystkie dostępne obiekty. |
| `UpdateDataSource` | `UpdateDataSourceEventArgs` | Reakcja na zmianę źródła. Rzadko nadpisywane.                                                                                                                                                                                           |
| `Action` | `ActionEventArgs` | Obsługa akcji wywołanej z toolbara/grida "Dodaj", "Edytuj", "Aktualizuj", "Usuń".                                                                                                                                                       |
| `CanDeleteRow` | `CanDeleteRowEventArgs` | Walidacja przed kasowaniem (zwrócenie błędu blokuje delete; w desktopie wyszarza „Usuń” — zob. „Usuwanie z listy”).                                                                                                                    |
| `SettingFocusedData` | `SettingFocusedDataEventArgs` | Ustalający wiersz w liście odpowiadający obiektowi na formularzu (może być inny).                                                                                                                                                       |

### Alternatywa: nadpisanie `OnXxx` zamiast podpinania eventu

Każdy z powyższych eventów ma w `ViewInfo` parę `protected virtual void OnXxx(args)`, która
tylko wywołuje event:

```csharp
public event CreateViewEventHandler CreateView;
protected virtual void OnCreateView(CreateViewEventArgs args) => CreateView?.Invoke(this, args);
// tak samo: OnInitContext, OnInitAllRowsContext, OnUpdateDataSource, OnSettingFocusedData,
// OnCanDeleteRow, OnAction
```

W **własnej podklasie** `ViewInfo` nadpisanie jest równoprawne i czystsze — bez delegata i bez
`InitializeComponent()` tylko po to, żeby go podpiąć:

```csharp
public class FakturyViewInfo : ViewInfo {

    public FakturyViewInfo() => ResourceName = "Faktury";

    protected override void OnInitContext(ContextEventArgs args) {
        base.OnInitContext(args);
        args.Context.TryAdd(() => new Params(args.Context));
    }

    protected override void OnCreateView(CreateViewEventArgs args) {
        base.OnCreateView(args);
        args.View = args.Session.GetHandel().Faktury.WgNumeru.CreateView();
    }
}
```

- **Wołaj `base.OnXxx(args)`** — to `base` odpala event; bez niego handlery podpięte z zewnątrz
  (`viewInfo.CreateView += ...`) nie zostaną wywołane.
- Wzorzec z eventami (`CreateView += ...` w konstruktorze / `InitializeComponent`) to spadek po
  designerze WinForms (`ViewInfo` jest `Component`) i dominuje w kodzie platformy (~1200 plików
  wobec kilkunastu z override). Nadal jest jedyną drogą dla ViewInfo tworzonego **inline**
  (`new ViewInfo()` w property extendera) — tam nie ma podklasy do nadpisania.

### Usuwanie z listy — `BeforeRemove`, `CanDeleteRow`, `GetCanDelete`

Kolejność po kliknięciu „Usuń” na liście (web i desktop; na formularzu dotyczy to `Grid`):

1. Event `Action` z `ActionEventArgs.Actions.BeforeRemove`: `SelectedData` = zaznaczone wiersze, `FocusedData` = `null`.
   - `args.Cancel = true` → koniec bez pytania (np. zamiast kasować, kod odpina relację).
   - `args.FocusedData = wynik` → platforma pokazuje wynik jak rezultat workera i kończy **bez pytania i bez usuwania**. Tak zastępuje się
     pytanie własnym komunikatem, np. odmową w `MessageBoxInformation`.
2. Pytanie platformy „Czy na pewno chcesz skasować zapis…?”.
3. Po „Tak”, dla każdego wiersza: `Row.GetCanDelete()`, event `CanDeleteRow` (`args.DisallowingException`),
   `Action` z `Remove` (`Cancel` pomija wiersz), `row.Delete()` → `OnDeleting`.

```csharp
viewInfo.Action += (sender, args) => {
    if (args.Action == ActionEventArgs.Actions.BeforeRemove)
        args.FocusedData = Linia.OdmowaUsuniecia([.. args.SelectedData.OfType<Linia>()]); // null = zwykłe pytanie
};
```

Pułapki:
- `GetCanDelete() == false` i `CanDeleteRow` z wyjątkiem w desktopie **wyszarzają** „Usuń”
 , a w webie odmawiają dopiero po „Tak”, przy
  `GetCanDelete` ogólnym „Nie można kasować zapisu '{0}'.”. Gdy przycisk ma działać i wyjaśniać odmowę —
  `BeforeRemove` + `FocusedData`.
- „Usuń” w formularzu otwartym z listy idzie przez nawigator (nawigator listy) — pytanie bez `BeforeRemove`. Regułę biznesową trzymaj też w `OnDeleting` wiersza.
- Desktop: przy sesji okna tylko do odczytu `BeforeRemove` nie jest przekazywany do ViewInfo. Do potwierdzenia
  na żywo, czy dotyczy to list w folderach.
- Zachowanie okna z `FocusedData` w obu klientach wynika z kodu; do potwierdzenia na żywo.

### Kanoniczna para `InitContext` + `CreateView`

```csharp
public FakturyViewInfo() {
    NewRowTable = "Faktura";
    ResourceName = "Faktury";

    InitContext += FakturyViewInfo_InitContext;
    CreateView  += FakturyViewInfo_CreateView;
}

private void FakturyViewInfo_InitContext(object sender, ContextEventArgs args) {
    args.Context.Set(new Params(args.Context));
}

private void FakturyViewInfo_CreateView(object sender, CreateViewEventArgs args) {
    var pars = args.Context.GetRequired<Params>();

    var view = args.Session.GetHandel().Faktury.WgNumeru.CreateView();
    view.AddExpression<Faktura>(f => f.Data >= pars.OdDaty && f.Data <= pars.DoDaty);

    if (pars.Filtr == FiltrFaktur.TylkoNiezatwierdzone)
        view.AddExpression<Faktura>(f => f.Stan == StanDokumentu.Bufor);

    args.DataSource = view;
}
```

W `InitContext` ustawiasz Params **w kontekście** (`args.Context.Set(...)`), żeby:
1. Pola filtru w `viewform.xml` (`EditValue="{FakturyViewInfo+Params.OdDaty}"`) mogły je odczytać.
2. `CreateView` mógł je odczytać przez `args.Context.GetRequired<Params>()`.

---

## Klasa parametrów (`Params` / `WParams` / lub inna nazwa)

`Params` to klasa publiczna (może być zagnieżdżona, ale trzeba uważać na identyfikator) dziedzicząca z `ContextBase` 
(lub z `Params` innego ViewInfo). 
Trzyma stan filtrów widoku — wartości pól z `FilterPanel`. Szczegóły dotyczące `ContextBase`, `InvokeChanged`, 
persistencji i kontekstu — patrz [contextbase.md](contextbase.md).

```csharp
public class Params : ContextBase {

    protected string key = "Handel.Faktury";

    public Params(Context context) : base(context) {
        Load();
    }

    public void Load() {
        filtr = LoadProperty(nameof(Filtr), key, FiltrFaktur.Wszystkie);
        osDaty = LoadProperty(nameof(OdDaty), key, Date.Today.GetFirstOfMonth());
    }

    private FiltrFaktur filtr;
    
    [Caption("Filtr")]
    public FiltrFaktur Filtr {
        get => filtr;
        set {
            filtr = value;
            Session.InvokeChanged();
            SaveProperty(nameof(Filtr), key);
        }
    }

    public object GetListFiltr() => Enum.GetValues(typeof(FiltrFaktur));
    
    private Date odDaty;
    
    [Caption("Od daty")]
    public Date OdDaty {
        get => odDaty;
        set {
            odDaty = value;
            Session.InvokeChanged();
            SaveProperty(nameof(OdDaty), key);
        }
    }

    public bool IsReadOnlyOdDaty() => filtr == FiltrFaktur.Wszystkie;
}
```

Konwencje:
- Każda property z `[Caption]` (lokalizowalna nazwa pola w UI).
- Setter wywołuje `Session.InvokeChanged()` — wymusza refresh View.
- `SaveProperty/LoadProperty` z kluczem zapisuje wartość w konfiguracji loginu (persystencja między sesjami).
- Metody `GetList<X>()` (opcjonalne) zwracają listę dozwolonych wartości (enum, `View`, `LookupInfo.Item`, tablica).
- Metody `IsReadOnly<X>()` / `IsVisible<X>()` (opcjonalne) sterują dostępnością/widocznością pola — bindowane z `viewform.xml`.

**Współdzielenie state przez Context**: jeśli kilka folderów ma operować na tej samej dacie / liście płac, można trzymać wartość w `Context[typeof(Date)]` / `Context[typeof(ListaPlac)]` zamiast w polu klasy — wtedy wszystkie ViewInfo widzące ten sam Context dzielą wartość.

---

## Filtrowanie View — paleta narzędzi

W handlerze `CreateView` masz do dyspozycji kilka mechanizmów. Wybieraj najprostszy, który załatwia sprawę:

```csharp
// 1) AddExpression — najczytelniejszy, LINQ tłumaczony na SQL
view.AddExpression<Faktura>(f => f.Data >= pars.OdDaty && f.Status == StatusDok.Zatwierdzony);

// 2) Condition + FieldCondition — proste porównania
view.Condition &= new FieldCondition.Equal("Magazyn", pars.Magazyn);

// 3) RowCondition.Exists — EXISTS subquery (relacje 1:N filtrowane przez dziecko)
view.Condition &= new RowCondition.Exists(
    "OsobyKontrahenci", "Kontrahent",
    new FieldCondition.Equal("OsobaKontaktowa", pars.Osoba));

// 4) FilterCondition — walidacja per-wiersz (gdy logika nie da się zSQL-ować, np. uprawnienia;
//    odczyt praw PRZED kolumnami wiersza — patrz rights-source.md)
view.FilterCondition += (s, e) => {
    if (e.Row is Faktura f)
        e.Accepted &= f.GetObjectRight() != AccessRights.Denied;
};

// 5) Zablokowanie operacji - lista na formularzu
if (pars.TylkoPodgląd) {
    view.AllowNew = false;
    view.AllowUpdate = false;
    view.AllowRemove = false;
}
```

Reguły wyboru:
- **`AddExpression`** — gdy filtr da się wyrazić jako LINQ na właściwościach kolumn. Preferowany.
- **`Condition &=`** — gdy potrzebujesz dołożyć `RowCondition` bezpośrednio (`Exists`, `Or`, gotowy obiekt) **oraz gdy filtrujesz po cechach (`Features.X`) — LINQ tego nie obsługuje**.
- **`FilterCondition`** — tylko jako ostatnia deska ratunku. Działa po stronie klienta, nie da się przez nią paginować/sortować po SQL-u.

### Filtrowanie po cechach (Features)

Cechy są dynamicznymi polami trzymanymi w osobnej tabeli — **nie są typowanymi properties klasy Row**. Dla cech używaj `FieldCondition` ze string-path `"Features.NazwaCechy"`:

```csharp
// Zwykłe pola Towaru — LINQ (preferowane, walidowane przy kompilacji)
view.AddExpression<Towar>(t => !t.Blokada && t.Typ == TypTowaru.Towar);

// Cechy — FieldCondition ze string-path (jedyna droga)
view.Condition &= new FieldCondition.Equal("Features.GrupaTowaru", "Telewizor");
view.Condition &= new FieldCondition.Equal("Features.Marka", "Samsung");
view.Condition &= new FieldCondition.GreaterEqual("Features.Przekatna", 50);
view.Condition &= new FieldCondition.LessEqual("Features.Przekatna", 75);
```

Path `"Features.NazwaCechy"` działa też w `LikeConditionProvider`, `OrderBy` widoku i bindingach `viewform.xml` (`EditValue="{Features.Marka}"`). Pełen opis cech (typy, składowanie, dostęp programowy) — patrz [features.md](features.md).

Pełen opis `RowCondition` (rodzaje, `Exists`, `Or`/`And`, użycie w `SubTable`) — patrz [rowcondition.md](rowcondition.md).

### Filtr po obiekcie (`Row`) — uważaj, z której sesji pochodzi

Filtr LINQ/`FieldCondition` porównuje `Row` z polem tabeli, więc porównywany obiekt musi
należeć do **tej samej sesji** co budowany widok. Kluczowe jest, skąd pochodzi obiekt filtra:

```csharp
// Obiekt z tej samej sesji co widok (np. pobrany z args.Session lub z
// args.Session.AuthorizationInfo.Operator) — używaj wprost:
view.AddExpression<Faktura>(f => f.Operator == pars.Operator);

// Obiekt z INNEJ sesji (przekazany z zewnątrz, z konfiguracji) — przepuść przez
// indeksator sesji widoku (odpowiednik session.Get):
var op = args.Session[pars.Operator];   // indeksator jest generyczny — bez rzutowania
view.AddExpression<Faktura>(f => f.Operator == op);
```

Niepotrzebny remap, gdy obiekt już jest z właściwej sesji, to szum; pominięty remap, gdy
obiekt jest z innej sesji, daje pusty/niepoprawny wynik. Reguła = rozpoznać źródło sesji
(zob. też zasadę „nie mieszaj sesji" w [safe-code.md](safe-code.md)).

---

## ViewInfo inline — jako property (lista osadzona na oknie/formularzu)

Obok wzorca „osobna klasa dziedzicząca `ViewInfo` + `[assembly: FolderView]`" istnieje
**lekki wariant inline**: zwykła property typu `ViewInfo` na obiekcie sterującym oknem
(DataSource) lub extenderze, z handlerem `CreateView` podpiętym w getterze. To naturalny
wybór dla list z nietrywialnym filtrowaniem **osadzonych na formularzu/oknie** (a nie
rejestrowanych jako samodzielny folder) — np. listy diagnostyczne, konfiguracyjne, podglądy.

```csharp
public ViewInfo MojeWpisyView {
    get {
        var vi = new ViewInfo();
        vi.CreateView += (sender, args) => {
            // start z klucza dobranego pod sortowanie/zakres (wykorzystuje indeks),
            // warunki dokładamy przez AddExpression (LINQ → WHERE, walidowane przy kompilacji)
            View view = args.Session.GetHandel().Faktury.WgDaty.CreateView();

            if (pars.Okres != FromTo.All) {
                DateTime od = (DateTime)pars.Okres.From;
                DateTime doD = (DateTime)(pars.Okres.To + 1);
                view.AddExpression<Faktura>(f => f.Data >= od && f.Data < doD);
            }

            args.DataSource = view;        // patrz niżej
        };
        return vi;
    }
}
```

W `pageform.xml`/`viewform.xml` `Grid` wiąże się z tą property: `EditValue="{MojeWpisyView}"`
(zob. skill `/soneta:form-xml`).

**Zwracanie wyniku i kontekst:**
- Gotowy `View` zwracaj przez **`args.DataSource = view;`** — to kanał domyślny i ogólniejszy.
  (Istnieje też `args.View`; oba sprowadzają się do tego samego, więc dla spójności używaj
  `args.DataSource`.)
- **Nie ustawiaj `view.Context` ani `args.Context` ręcznie**, jeśli kontekst ma być
  standardowy dla okna — framework przypisuje go automatycznie. Jawne ustawienie potrzebne
  tylko, gdy świadomie chcesz **inny** kontekst niż domyślny okna.

**Dobór klucza + `AddExpression`.** Twórz `View` z klucza najlepszego do sortowania/zakresu
(np. `WgDaty` dla danych operacyjnych z datą), a warunki dokładaj `AddExpression`. Łączy to
indeks klucza (porządek, zakres czasowy — ważne dla tabel operacyjnych guided, zob.
[safe-code.md](safe-code.md) §6.3) z czytelnym, kompilowanym filtrem LINQ.

**Stan filtrów + automatyczne odświeżanie (`[Accessor(AutoChange = true)]`).** Filtry można
trzymać w klasie `Params : ContextBase` (persistencja przez `SaveProperty`/`LoadProperty`,
zob. [contextbase.md](contextbase.md)) **albo** jako property wprost na obiekcie sterującym
oknem, gdy persistencja jest zbędna. W tym drugim przypadku, zamiast ręcznie wołać
`Session.InvokeChanged()` w setterze, oznacz property atrybutem `[Accessor(AutoChange = true)]`
— framework sam odświeży UI przy zmianie wartości, więc property może być zwykłą
auto-property:

```csharp
[Accessor(AutoChange = true)]
[Caption("Okres")]
public FromTo Okres { get; set; } = FromTo.Day(Date.Today);

[Accessor(AutoChange = true)]
[Caption("Operator")]
public Operator Operator { get; set; }   // default ustaw w konstruktorze z AuthorizationInfo
```

Ręczny `InvokeChanged` w setterze ma sens tylko, gdy oprócz odświeżenia trzeba wykonać
dodatkowe przeliczenie. Property bindowane do `SelectedValue`/`FocusedValue` gridu **nie**
wymagają nawet `AutoChange` — sama zmiana zaznaczenia/fokusu przelicza pola zależne.

Wybór nośnika stanu filtrów wpływa na bindowanie paska filtra (`Flow Class="DataBar"`
wewnątrz `Grid`, zob. skill `/soneta:form-xml`): filtry w `Params` (kontekst) → pasek z
`DataContext="{Context}"` i bindy `{Params.Pole}`; filtry na obiekcie sterującym → pasek bez
`DataContext` (dziedziczy `{DataSource}`) i bindy wprost `{Pole}`.

### Własna pozycja w menu „Dodaj” listy na formularzu

Menu „Dodaj” grida buduje się **wyłącznie z `NewRowAttribute`** — workerów z `[Action]` w nim nie
ma. Własną pozycję (np. „Wiele elementów...”) dodaje `ViewInfo` listy:

```csharp
[Serializable]
public sealed class WieleElementowNewRow() : NewRowAttribute("Wiele elementów...", typeof(Element));

public ViewInfo ElementyView {
    get {
        var vi = new ViewInfo();
        vi.CreateView += (_, args) => {
            var view = Dokument.Elementy.CreateView();      // pokazuje też wiersze dodane w sesji formularza
            view.NewRows = [.. args.Session.GetModul().Elementy.GetNewRowAttributes(),
                            new WieleElementowNewRow()];
            args.DataSource = view;
        };
        vi.Action += (_, args) => {
            if (args.Action != ActionEventArgs.Actions.AddNew || args.NewRowAttribute is not WieleElementowNewRow)
                return;                                     // pozostałe pozycje — standardowa ścieżka
            args.FocusedData = QueryContextInformation
                .Create<WieleElementowParams>(DodajWiele)   // handler zwraca null = bez formularza wiersza
                .SetCaption("Dodaj wiele elementów");
        };
        return vi;
    }
}
```

- `RowType` podklasy = typ wiersza z formularzem, inaczej pozycja jest odrzucana; podklasa `[Serializable]`.
- Domyślne pozycje tabeli: `GetNewRowAttributes()` tabeli — bez nich menu ma tylko własną pozycję.
- Handler na formularzu edycji: zmiany w `Session.Logout(true)` + `CommitUI()`, **bez `Save`**
  (zapisuje formularz); zwrot `null` = bez otwierania formularza wiersza. Wariant
  `CreateForTypes(…)` + `AcceptHandler` — action-result.md.
- Bez `SetCaption` tytuł okna parametrów to ogólne „Parametry”.
- Grid przełącz z `EditValue="{Kolekcja}"` na `EditValue="{New Extender.ElementyView}"` (`/soneta:form-xml`).
- Pozycje menu z `[assembly: NewRow]` — `/soneta:business-xml`, generated-classes.md.

---

## Powiązanie z `viewform.xml`

`ResourceName` → program wyszuka plik `<ResourceName>.viewform.xml`. Pola formularza bindują się do właściwości 
ViewInfo i jego `Params` przez składnię `{NazwaViewInfo+Params.Nazwa}`:

```xml
<DataForm xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xmlns="http://www.enova.pl/schema/form.xsd"
          xsi:schemaLocation="http://www.enova.pl/schema/form.xsd https://www.enova.pl/schema/form.xsd">
  
  <Flow Name="FilterPanel">
    <Field EditValue="{FakturyViewInfo+Params.OdDaty}"
           CaptionHtml="Od daty"
           Width="20"/>
    <Field EditValue="{FakturyViewInfo+Params.Filtr}"
           CaptionHtml="Filtr"
           Width="20"/>
  </Flow>

  <Grid Name="List" OrderBy="Data">
    <Field EditValue="{Numer}" CaptionHtml="Numer" Width="20"/>
    <Field EditValue="{Data}" CaptionHtml="Data" Width="12"/>
    <Field EditValue="{Kontrahent}" CaptionHtml="Kontrahent" Width="35"/>
    <Field EditValue="{WartoscBrutto}" CaptionHtml="Brutto" Width="13" Footer="Sum"/>
  </Grid>
</DataForm>
```

Reguły bindowania:
- `EditValue="{NazwaProperty}"` w Grid — pole z aktualnego wiersza.
- `EditValue="{NazwaViewInfo+Params.NazwaProperty}"` w FilterPanel — właściwość z `Params` (klasa zagnieżdżona).
- `Visibility="{NazwaViewInfo+Params.IsVisibleXxx()}"`, `IsReadOnly="{NazwaViewInfo+Params.IsReadOnlyXxx()}"` — wywołanie metody (z `()`).
- `Appearance` z `Condition="{?[FlagaBlokady] = True}"` — formatowanie warunkowe wiersza.
- `Footer="Sum"` - kolumny liczbowe mogą mieć sumę w stopce.

Pełna gramatyka `viewform.xml` (DataForm, Page, Group, Grid, Field, Stack, Flow, Command, Appearance, GroupBy, Renderable, CaptionHtml, Footer, Class) — używaj skilla **`/soneta:form-xml`**. Bez niego wygenerowany XML łatwo zawiera nieistniejące elementy.

---

## Pełny przykład minimalny

Klasa C#:

```csharp
using System;
using Soneta.Business;
using Soneta.Business.UI;
using Soneta.Handel;
using Soneta.Types;

[assembly: FolderView("Handel/Faktury własne", TableName = "Faktura",
    Priority = 50, GroupIndex = 1, IconName = "dokument_wy",
    ViewType = typeof(Soneta.Handel.UI.FakturyViewInfo))]

namespace Soneta.Handel.UI;

public class FakturyViewInfo : ViewInfo {

    public FakturyViewInfo() {
        NewRowTable = "Faktura";
        ResourceName = "Faktury";
        AllowNewInPlace = false;

        InitContext += FakturyViewInfo_InitContext;
        CreateView  += FakturyViewInfo_CreateView;
    }

    private void FakturyViewInfo_InitContext(object sender, ContextEventArgs args) {
        args.Context.Set(new Params(args.Context));
    }

    private void FakturyViewInfo_CreateView(object sender, CreateViewEventArgs args) {
        var pars = args.Context.GetRequired<Params>();

        var view = args.Session.GetHandel().Faktury.WgNumeru.CreateView();
        view.AddExpression<Faktura>(f => f.Data >= pars.OdDaty && f.Data <= pars.DoDaty);
        if (pars.Filtr == FiltrFaktur.TylkoNiezatwierdzone)
            view.AddExpression<Faktura>(f => f.Stan == StanDokumentu.Bufor);

        args.DataSource = view;
    }

    public enum FiltrFaktur { Wszystkie, TylkoZatwierdzone, TylkoNiezatwierdzone }

    public class Params : ContextBase {
        private const string key = "Handel.Faktury";

        public Params(Context context) : base(context) {
            odDaty = LoadProperty(nameof(OdDaty), key, Date.Today.GetFirstOfMonth());
            doDaty = LoadProperty(nameof(DoDaty), key, Date.Today);
            filtr  = LoadProperty(nameof(Filtr), key, FiltrFaktur.Wszystkie);
        }

        private Date odDaty;
        
        [Caption("Od daty")]
        public Date OdDaty {
            get => odDaty;
            set { odDaty = value; Session.InvokeChanged(); SaveProperty(nameof(OdDaty), key); }
        }

        private Date doDaty;
        
        [Caption("Do daty")]
        public Date DoDaty {
            get => doDaty;
            set { doDaty = value; Session.InvokeChanged(); SaveProperty(nameof(DoDaty), key); }
        }

        private FiltrFaktur filtr;
        
        [Caption("Filtr")]
        public FiltrFaktur Filtr {
            get => filtr;
            set { filtr = value; Session.InvokeChanged(); SaveProperty(nameof(Filtr), key); }
        }
    }
}
```

Towarzyszący `Faktury.viewform.xml`:

```xml
<DataForm xmlns="...">
  <Flow Name="FilterPanel">
    <Field EditValue="{FakturyViewInfo+Params.OdDaty}" CaptionHtml="Od"     Width="15"/>
    <Field EditValue="{FakturyViewInfo+Params.DoDaty}" CaptionHtml="Do"     Width="15"/>
    <Field EditValue="{FakturyViewInfo+Params.Filtr}"  CaptionHtml="Filtr"  Width="25"/>
  </Flow>

  <Grid Name="List" OrderBy="Numer">
    <Field EditValue="{Numer}"        CaptionHtml="Numer"      Width="20"/>
    <Field EditValue="{Data}"         CaptionHtml="Data"       Width="12"/>
    <Field EditValue="{Kontrahent}"   CaptionHtml="Kontrahent" Width="35"/>
    <Field EditValue="{WartoscBrutto}" CaptionHtml="Brutto"    Width="13" Footer="Sum"/>
  </Grid>
</DataForm>
```

---

## Pułapki i dobre praktyki

- **`AllowNew`/`AllowUpdate`/`AllowRemove`** ustawiaj w `CreateView`, nie w konstruktorze — operują na świeżym `View` tworzonym przy każdym wejściu do folderu.
- **`InitContext` musi poprzedzać `CreateView`** w łańcuchu zależności: w `InitContext` wsadzasz `Params` do 
  kontekstu, w `CreateView` je odczytujesz przez `args.Context.GetRequired<Params>()`. Nie próbuj odwrotnej kolejności.
- **`Session.InvokeChanged()` w setterach Params** jest obowiązkowe — bez niego zmiana pola filtru nie odświeży listy.
- **`SaveProperty`/`LoadProperty`** używają klucza per-ViewInfo (`"CRM.Kontrahenci"`, `"Handel.Faktury"`). Trzymaj go w stałej, żeby zmiana nazwy nie skasowała zapisanych preferencji.
- **`static` pola jako pamięć ostatniej wartości** między sesjami — tylko gdy świadomie godzisz się na współdzielenie między równoległymi loginami (`BusApplication` jest multithreaded — patrz "Thread-safety" w głównym `SKILL.md`). Domyślnie preferuj `SaveProperty`/`LoadProperty`.
- **Nazewnictwo**: nazwa klasy `<NazwaTabeli>ViewInfo` (l.mn. dla list — `KontrahenciViewInfo`, `FakturyViewInfo`), 
  namespace zgodny z modułem (`Soneta.Handel.UI`). Identyfikatory domenowe po polsku, systemowe po angielsku — patrz 
  "Konwencje nazewnicze" w głównym `SKILL.md`.
- **`FilterCondition` to ostatnia deska ratunku** — działa po wczytaniu wierszy, ogranicza wydajność. Jeśli się da, przepisz na `AddExpression` lub `RowCondition.Exists`.
- **Kod biznesowy vs UI**: handlery `CreateView`/`InitContext` to UI. Nie wołaj z nich workera biznesowego, jeśli ten ma działać poza interfejsem — wydziel logikę do zwykłej metody operującej na `SubTable`/`Session`.
