# Formularze budowane dynamicznie

Jak zbudować formularz, w którym liczba pól albo zakładek nie jest znana z góry — bo wynika
z konfiguracji, ze słownika albo z listy pozycji. Trzy techniki: **bindowanie po indeksie**
(najprostsza, wystarcza w większości przypadków), **generowanie elementów z kodu** przez
`<Template>` i **zakładki powtarzalne** przez `MultiDataSource` (§4) — gdy powtarza się cała
zakładka, a nie pojedyncze pole.

Po drodze pułapka, która dotyczy dwóch pierwszych: **układ formularza jest cache'owany** (§3).

---

## 1. Bindowanie po indeksie — `{Kolekcja[i].Właściwość}`

W wyrażeniu `{...}` można zejść do elementu kolekcji po indeksie. Indeksować da się w każdym
atrybucie bindowanym, nie tylko w `EditValue`:

```xml
<Group CaptionHtml="Zgody marketingowe" LabelWidth="30">
  <Field CaptionHtml="{Zgody[0].Nazwa}" EditValue="{Zgody[0].Udzielona}"
         IsReadOnly="{Zgody[0].Zablokowana}" Visibility="{Zgody[0].Dostepna}" />
  <Field CaptionHtml="{Zgody[1].Nazwa}" EditValue="{Zgody[1].Udzielona}"
         IsReadOnly="{Zgody[1].Zablokowana}" Visibility="{Zgody[1].Dostepna}" />
  <Field CaptionHtml="{Zgody[2].Nazwa}" EditValue="{Zgody[2].Udzielona}"
         IsReadOnly="{Zgody[2].Zablokowana}" Visibility="{Zgody[2].Dostepna}" />
</Group>
```

Strona kodu to zwykła kolekcja prostych obiektów wystawiona jako property:

```csharp
public class Zgoda {
    public string Nazwa { get; init; }

    [Accessor(AutoChange = true)]
    public bool Udzielona { get; set; }

    public bool Zablokowana { get; init; }
    public bool Dostepna { get; init; }
}

private List<Zgoda> zgody;

public List<Zgoda> Zgody => zgody ??= WczytajZgody();
```

### Zasady, których trzeba pilnować

| Zasada | Dlaczego |
|--------|----------|
| Kolekcja musi być `IList` — `List<T>` albo `T[]` | `IEnumerable<T>` (np. wynik `.Select()`) nie da się indeksować |
| Property musi zwracać **stabilną instancję** | `ToArray()` przy każdym `get` tworzy nowe obiekty i zapis wartości przepada — buforuj w polu, jak wyżej |
| Ostatnie ogniwo ścieżki musi być property z setterem | Zapisywalne jest `{Kolekcja[0].Pole}`, ale nie samo `{Kolekcja[0]}` |
| Indeks poza zakresem daje pustą wartość | Nie wysypie formularza, więc nadmiarowe pola można ukryć przez `Visibility` |
| Elementy kolekcji to zwykłe obiekty | Nie muszą być obiektami biznesowymi |

Pola pomocnicze na takim obiekcie oznaczaj `[Accessor(AutoChange = true)]` — bez tego zmiana nie
przejdzie przez sesję i formularz nie odświeży pól zależnych.

### Stała liczba pól, zmienna zawartość

Gdy maksymalna liczba pozycji jest znana (np. „do pięciu rachunków bankowych"), wypisz wszystkie
w XML i steruj widocznością nadmiarowych. Nie musisz wtedy generować niczego z kodu:

```xml
<Field CaptionHtml="{Rachunki[3].Opis}" EditValue="{Rachunki[3].Numer}"
       Visibility="{Rachunki[3].Istnieje}" />
```

---

## 2. Generowanie elementów z kodu — `<Template RenderMethodName="...">`

Gdy liczba pozycji naprawdę nie jest znana z góry, `<Template>` z atrybutem `RenderMethodName`
działa jak generator: metoda wskazana w atrybucie dostaje szablon i klonuje go tyle razy, ile
potrzeba. Sam `<Template>` znika z gotowego formularza — zostają wyłącznie klony.

```xml
<Group Name="PanelOpcji" CaptionHtml="Wybierz zakres">
  <Template Name="OpcjaTemplate" DataContext="{new ZakresExtender}"
            RenderMethodName="RenderujOpcje">
    <Field />
  </Template>
</Group>
```

```csharp
public void RenderujOpcje(TemplateElement template) {
    for (int i = 0; i < Opcje.Count; i++) {
        var field = (FieldElement)template.CloneInPlace();

        field.Name = "Opcja" + i;                          // patrz uwaga niżej
        field.CaptionHtml = Opcje[i].Nazwa.HtmlEncode();
        field.EditValue = $"{{Opcje[{i}].Zaznaczona}}";    // checkbox
    }
}
```

Metoda jest szukana na obiekcie wskazanym przez `DataContext` szablonu (extender, worker, klasa
parametrów). Na klonie ustawia się to samo, co pisze się w XML: `CaptionHtml`, `EditValue`,
`CheckedValue`, `Class`, `Width`, `Visibility`.

Wariant radio — wszystkie klony wskazują **jedną** property, a różnią się `CheckedValue`:

```csharp
field.EditValue = "{WybranaOpcja}";
field.CheckedValue = Opcje[i].Kod;
```

> **⚠️ Nadawaj klonom jawne, unikalne `Name`.** Klony dziedziczą nazwę z szablonu, a duplikaty
> silnik rozróżnia, doklejając do nich kolejny numer z globalnego licznika. Nazwa kontrolki staje
> się wtedy nieprzewidywalna — nie odwołasz się do niej z kodu ani z testu.

---

## 3. ⚠️ Pułapka: układ formularza jest cache'owany

To najdroższy błąd w tym temacie.

Zbudowany układ formularza jest **zapamiętywany i współdzielony** — kod z `RenderMethodName`
wykonuje się przy budowie układu, a nie przy każdym otwarciu okna. Klucz, pod którym układ jest
zapamiętany, **nie obejmuje danych edytowanego rekordu**. Skutek: pierwszy otwarty rekord
„zabetonuje" wygenerowane pola dla wszystkich następnych.

**Reguła:** w układ wolno wypiekać tylko to, co wynika z **typu i konfiguracji** (a więc jest takie
samo dla wszystkich rekordów). Wszystko, co zależy od konkretnego rekordu, przekazuj
**bindowaniem** `{...}` — wtedy liczy się przy każdym przeliczeniu formularza.

```csharp
// ŹLE — treść konkretnego rekordu wpisana na sztywno w układ
field.CaptionHtml = dokument.Kontrahent.Nazwa.HtmlEncode();

// DOBRZE — układ zawiera binding, wartość liczy się przy każdym otwarciu
field.CaptionHtml = $"{{Pozycje[{i}].NazwaKontrahenta}}";
```

Ta sama zasada dotyczy `Renderable`, które również liczy się raz przy budowie układu — dlatego
nadaje się wyłącznie do warunków licencyjnych i środowiskowych. Do warunków zależnych od danych
używaj `Visibility`.

Jeśli liczba generowanych pól naprawdę musi zależeć od danych, potrzebujesz osobnego układu dla
każdego wariantu — a to znaczy, że o wyborze wariantu musi decydować coś, co wchodzi w klucz
układu (typ, tryb, konfiguracja). W praktyce prościej jest wygenerować pola dla maksymalnej liczby
pozycji i ukrywać nadmiarowe przez `Visibility` — **ale nie wewnątrz kolekcji**, patrz niżej.

### 3.1. `Visibility` **nie działa na kolumnie gridu** (ani innej kolekcji)

To najczęstsza pułapka tej rady, bo **milczy**: nie ma błędu, nie ma ostrzeżenia, kolumna po prostu
zostaje widoczna na zawsze.

Platforma filtruje dzieci kolekcji (`Grid`, `Cards`, …) **jeden raz**, przy budowie układu, i bierze pod
uwagę **surowy napis** atrybutu `Visibility`: pusty albo nierozpoznany daje `Visible`, rozpoznawane są
tylko enum (`Visible`/`Hidden`/`Collapsed`) i literały `0`/`1`/`true`/`false`. Napis `"{PokazKolumne3}"`
nie jest żadnym z nich, więc **binding nigdy nie jest liczony**. `Visibility` na kolumnie gridu działa
wyłącznie jako wartość stała wpisana w XML (`Visibility="false"`), co przy warunku zależnym od danych
jest bezużyteczne.

**Rozwiązanie: zbuduj kolekcję w kodzie** — w pageformie zostaje pusty kontener, a `GridElement`
razem z kolumnami powstaje w metodzie renderującej:

```xml
<Stack Width="*" Height="*" RenderMethodName="RenderMacierz" RenderKey="{IloscKolumn}" />
```

```csharp
public void RenderMacierz(UIElement element) {
    var kontener = (ContainerElement)element;
    kontener.Elements.Clear();

    var grid = new GridElement {
        EditValue = "{Wiersze}", Width = "*", Height = "*",
        OrderBy = "Lp", EditInPlace = true, NewInPlace = true, IsToolbarVisible = true };

    for (var n = 1; n <= IloscKolumn; n++)
        grid.Elements.Add(new FieldElement {
            CaptionHtml = "Kolumna {0}".TranslateFormat(n),
            EditValue = "{Wartosc" + n + "}", Width = "20" });

    kontener.Elements.Add(grid);
}
```

`RenderKey` spięty z liczbą kolumn wymusza przerysowanie po jej zmianie — metoda renderująca idzie od
nowa w obu klientach.

Taki wzorzec stosuje m.in. okno wyników deduplikacji kontrahentów w CRM: pusty `<Stack>` z
`RenderMethodName`/`RenderKey` i cały grid z pętlą po kolumnach budowany w kodzie.

Alternatywa deklaratywna: `Renderable="{Warunek}"` na zadeklarowanych kolumnach. W odróżnieniu od
`Visibility` **jest** liczone akcesorem i usuwa element z drzewa
przed budową układu, więc kolumna znika z drzewa **przed** budową układu i powyższy filtr przestaje mieć
znaczenie. Nadal jednak liczy się raz na budowę układu, więc bez `RenderKey` nie zareaguje na zmianę
danych — i nie ma dla niego precedensu wewnątrz kolekcji.

---

## 4. Zakładki powtarzalne — `MultiDataSource`

Gdy powtarza się **cała zakładka**, a nie pojedyncze pole. Jeden `<Page>` w jednym pliku
`*.pageform.xml` rozwija się w **tyle zakładek, ile elementów ma wskazana kolekcja**, a każda
dostaje swój element jako `DataContext`.

```xml
<Page Name="KatalogPage" MultiDataSource="{Katalogi}" CaptionHtml="{PodpisKatalogu}">
  <!-- {BazyOpis}, MethodName="Usun" — to wszystko na ELEMENCIE kolekcji -->
  <Field EditValue="{BazyOpis}" />
  <Command CaptionHtml="Usuń" MethodName="Usun" />

  <!-- do obiektu formularza trzeba zejść JAWNIE -->
  <Command CaptionHtml="Dodaj" DataContext="{Zestaw}" MethodName="NastepnyKatalog" />
</Page>
```

**Kontrakt:**

| Reguła | Skutek |
|---|---|
| Atrybut wyłącznie na `<Page>` | inaczej błąd walidacji względem `Form.xsd` |
| Wartość **musi** być ścieżką w klamrach | inaczej `ArgumentException` |
| Korzeń ścieżki = **obiekt danych formularza** | nie obiekt zakładki ani kontekst rodzica |
| Zwraca `IEnumerable` | inny typ = brak zakładek, bez błędu |
| `DefaultVisible="false"` wyłącza stronę całkowicie | także wszystkie jej powtórzenia |

### ⚠️ Cicha porażka

Zła ścieżka, zły typ albo pusta kolekcja dają **ten sam efekt: brak zakładki, bez błędu i bez
komunikatu** (`GetMultiDataSource` zwraca `null` i nikt tego nie zgłasza). Diagnoza: sprawdzić,
czy getter kolekcji jest **w ogóle wołany** — jeśli nie, to ścieżka; jeśli tak, to dane.

### Źródło: właściwość albo extender

```xml
MultiDataSource="{Katalogi}"                                  <!-- właściwość obiektu danych -->
MultiDataSource="{new MojExtender.GetMultiPages()}"           <!-- metoda extendera -->
MultiDataSource="{New MojExtender.Strony}"                    <!-- właściwość extendera -->
```

Extender to zwykły worker (`[assembly: Worker(typeof(...))]`), zwykle
`Business.Generic.RowBasedWorker<T>`. Wybieraj go, gdy kolekcja jest czysto prezentacyjna, zależy
od kontekstu UI albo wymaga cache'owania.

### Wymagania wobec kolekcji

1. **Tani getter bez efektów ubocznych** — wołany po **każdej** komendzie
   i przy każdej zmianie danych,
   nie tylko przy otwarciu okna.
2. **Stabilna tożsamość elementów** — WinForms dopasowuje istniejące zakładki przez
   `Equals` na źródle danych. Getter oddający
   za każdym razem **nowe obiekty bez `Equals`** powoduje rozbiórkę i odbudowę całego paska
   zakładek przy każdej zmianie danych. Kolekcja wierszy (`Row`) problemu nie ma — tożsamość
   daje ORM. Kolekcja obiektów pomocniczych wymaga cache'a w extenderze.
3. **Bez wierszy skasowanych** — filtruj po `RowState`, inaczej zostaje zakładka-duch.
4. **Jawna kolejność** (`OrderBy`) — inaczej zakładki przestawiają się w trakcie pracy.

### Pozostałe pułapki

- **Sufiks `_m{i}`** — klient HTML dopisuje go do **każdego** `Name` w poddrzewie strony. Dotyczy testów i `FormActionResult.PageName`: dopasowanie idzie
  `Name + "Page"` → `CaptionHtml` → policzony podpis, więc zakładkę powtarzalną wskazuje się
  **podpisem**, nie nazwą.
- **Przebudowa tylko przy zmianie liczby** — okno porównuje liczniki elementów i dopiero wtedy przebudowuje
  całe drzewo kontrolek. Podmiana elementu przy tej samej liczbie **nie** odświeży zakładek w kliencie HTML.
- **Pusta kolekcja = zero zakładek.** Nie ma „jednej zakładki domyślnej" — jeśli zakładka ma być
  zawsze, `MultiDataSource` jest złym narzędziem.
- **⚠️ WinForms sortuje zakładki po podpisie, HTML nie.** Wszystkie instancje mają to samo
  `Priority` (pochodzą z jednego opisu formularza), więc WinForms sortuje je po podpisie, a klient HTML
  wstawia je w kolejności kolekcji. Skutek: „Katalog 10" wypada na WinForms **przed** „Katalog 2",
  a oba klienty pokazują inny porządek. **Podpis musi sortować się tak samo jak kolekcja** — numer wyrównany
  (`Lp.ToString().PadLeft(2)`, `Lp.ToString("D3")`), nie surowy.
- **Dwa klienty, dwie implementacje** — wspólny jest tylko opis formularza. Każdą zmianę
  sprawdzać w obu.

### `MultiDataSource` czy `<Template>`/`<Grid>`?

| | `MultiDataSource` | `<Template>` / `<Grid>` |
|---|---|---|
| Jednostka powtórzenia | **zakładka** — osobny kontekst pracy | **wiersz** w jednym ekranie |
| Kiedy | element ma własny komplet pól i własne komendy | pozycje ogląda się razem, porównuje, przestawia |
| Rozsądna liczba | jednostki–dziesiątki (każda zmiana liczby to przebudowa okna) | dowolna |



---

## 5. Nazwa pliku `*.form.xml` musi być globalnie unikalna

Zasoby formularzy są odnajdywane po **samej nazwie pliku** — bez ścieżki i bez przestrzeni nazw.
Plik `Adres.form.xml` w dodatku trafia więc do tej samej puli, co plik o tej nazwie w bibliotece
platformy, i może go przesłonić.

**Zalecenie:** nazwy formularzy współdzielonych (`*.form.xml` dołączanych przez `<Include>`)
prefiksuj nazwą dodatku, np. `MojDodatek.Adres.form.xml`. Plików `*.pageform.xml` i
`*.viewform.xml` problem dotyczy w mniejszym stopniu, bo ich nazwy zaczynają się od nazwy typu,
ale zasada jest ta sama.
