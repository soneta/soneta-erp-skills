---
name: form-xml
description: "Specjalistyczna wiedza o WŁASNOŚCIOWYM formacie plików form.xml platformy Soneta (enova365) — bez tego skilla Claude generuje błędne XML z nieistniejącymi elementami. Dotyczy dodatków partnerów i kodu samej platformy (repozytorium źródłowe Soneta, moduły standardowe). ZAWSZE używaj tego skilla gdy użytkownik: (1) prosi o utworzenie lub modyfikację pliku pageform.xml, viewform.xml, form.xml, lookupform.xml lub gridform.xml dla platformy Soneta (enova365); (2) pyta o elementy DataForm, Page, Group, Grid, Field, Row, Stack, Flow, Command, Include, Appearance, GroupBy w Soneta; (3) pyta o składnię EditValue, DataContext, Visibility, RowCondition, Renderable, CaptionHtml, Footer, Class lub układ UI formularzy Soneta; (4) pokazuje istniejący plik form.xml/pageform.xml/viewform.xml i pyta o jego strukturę lub chce go rozszerzyć; (5) pyta o warunkową widoczność, formatowanie warunkowe (Appearance), bindowanie danych lub wzorce UI w Soneta/enova365."
---

# Soneta Form XML - Formularze UI

## Mapa skilla

Ten plik zawiera **rdzeń składni**: strukturę dokumentu, kontenery, `Field`, `Class`, `Appearance`.
Tematy rozwinięte są w `references/`:

| Zagadnienie | Dokument |
|---|---|
| Listy i kolekcje — `Grid`, kolumny, `ViewInfo`, multi-select, pasek filtra `DataBar` | [references/collections-grids.md](references/collections-grids.md) |
| Bindowanie — powiązanie pliku z typem, zakładki wielookienne, `DataContext`, składnia `{...}`, RowCondition | [references/binding.md](references/binding.md) |
| Kompletne przykłady pageform/viewform/form | [references/examples.md](references/examples.md) |
| Projektowanie okien (UX), pozycja etykiet, weryfikacja wizualna zrzutem ekranu | [references/ux-design.md](references/ux-design.md) |
| Formularze dynamiczne — `{Kolekcja[i].Pole}`, `<Template RenderMethodName>` | [references/dynamic-forms.md](references/dynamic-forms.md) |
| Pełna specyfikacja elementów i wartości `Class` | [references/ELEMENTS.md](references/ELEMENTS.md) |
| Schemat XSD | [references/Form.xsd](references/Form.xsd) |

## Lokalizacja plików — biblioteka `.UI`

Wszystkie definicje interfejsu użytkownika (`pageform.xml`, `viewform.xml`, `gridform.xml`,
`lookupform.xml`, `form.xml`, a także ViewInfo i extendery UI) umieszcza się w **bibliotece UI**
odpowiadającej modułowi biznesowemu — o nazwie modułu z sufiksem **`.UI`**:

| Moduł biznesowy | Biblioteka UI |
|---|---|
| `Soneta.Handel` | `Soneta.Handel.UI` |
| `Soneta.Business` | `Soneta.Business.UI` |
| `Soneta.CRM` | `Soneta.CRM.UI` |

Cel: **rozdzielenie logiki biznesowej od prezentacji**. Moduł biznesowy nie ma (i nie może mieć)
referencji do warstwy UI ani do innych modułów biznesowych; biblioteka `.UI` **może** referować
wiele modułów biznesowych, dzięki czemu formularz sięga po typy z różnych obszarów. Dlatego
formularze obiektów z `Soneta.X` zapisuj w projekcie `Soneta.X.UI`, nie obok klas biznesowych.

## Typy plików formularzy

| Typ pliku | Wzorzec nazwy | Przeznaczenie |
|-----------|---------------|---------------|
| **pageform.xml** | `{DataType}.{PageName}.pageform.xml` | Zakładka formularza edycji obiektu |
| **Config.*.pageform.xml** | `Config.{Nazwa}.pageform.xml` | Strona okna Opcji (Ustawienia); `CaptionHtml` z `/` = hierarchia drzewa Opcji — [references/binding.md](references/binding.md#strony-okna-opcji-konfiguracja) |
| **viewform.xml** | `{NazwaWidoku}.viewform.xml` | Widok listy zarejestrowanej jako folder (listy główne) |
| **gridform.xml** | `{IdentyfikatorListy}.gridform.xml` | Indywidualne ustawienia listy na formularzu |
| **lookupform.xml** | `{ResourceName}.lookupform.xml` | Lista wyboru (lookup) — nazwa niżej, „Którą `lookupform` bierze pole” |
| **form.xml** | `{Nazwa}.form.xml` | Współdzielony fragment UI (include) |

**Przykłady pageform.xml:** `Towar.Ogolne.pageform.xml`, `Kontrahent.Adresy.pageform.xml`

Jak plik wiąże się z typem obiektu (nazwa pliku, `DataType`, `FolderViewAttribute`) i jak system
składa wiele zakładek w jedno okno — [references/binding.md](references/binding.md).

## Struktura dokumentu

Każdy plik formularza zaczyna się od deklaracji XML i elementu `DataForm`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<DataForm xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xmlns:xsd="http://www.w3.org/2001/XMLSchema"
          xmlns="http://www.enova.pl/schema/form.xsd"
          xsi:schemaLocation="http://www.enova.pl/schema/ https://www.enova.pl/schema/form.xsd">
  <!-- zawartość -->
</DataForm>
```

Kompletne pliki do skopiowania: [references/examples.md](references/examples.md).

### Atrybuty DataForm

| Atrybut | Opis |
|---------|------|
| `Priority` | Kolejność zakładek (domyślnie 100, niższa = wcześniej) |
| `RightName` | Opcjonalny. Nazwa uprawnienia do zakładki |
| `Contexts` | Warunki licencyjne, np. `"Licence.HAN \| Licence.FA"`. **Strona dla użytkownika pulpitu (web user) musi mieć warunek licencji** (np. `Contexts="License.PLN"`) — bez niego strona jest ukryta, a folder z `ObjectPage` znika razem z nią (`/soneta:programming`, viewinfo.md) |
| `ViewType` | Typ widoku: `None`, `Dialog`, `Form`, `Folder` |
| `Mode` | Tryb: `None`, `Form`, `Folder`, `Wizard`, `Modal`, `Popup`, `Frame` |
| `DataType` | Pełna nazwa typu, gdy nie wynika z nazwy pliku. **Wymagany dla zakładki dodatku do typu z obcej biblioteki** (np. kontrahent) — [references/binding.md](references/binding.md) |

## Wspólne atrybuty elementów

| Atrybut | Opis |
|---------|------|
| `Name` | Identyfikator elementu (dostępny w kodzie C#) |
| `Class` | Klasy stylów (lista wartości oddzielonych spacją) |
| `DataContext` | Zmienia kontekst danych dla elementu i elementów podrzędnych — także dla jego własnych `Visibility`/`IsReadOnly`/`{…}` |
| `Visibility` | Warunek widoczności (bindowalne): `true`/`false`/`{wyrażenie}` — liczony z **własnego** `DataContext` elementu |
| `Renderable` | Czy element w ogóle powstaje — liczone **raz**, przy budowie układu (patrz niżej) |
| `Width` | Szerokość **samego pola edycyjnego** w znakach lub px; `"*"` = wypełnij |
| `LabelWidth` | Szerokość samej etykiety |
| `OuterWidth` | Szerokość **etykiety razem z polem** — tym wyrównuje się kolumny |
| `Height` | Wysokość w wierszach lub px; `"*"` = wypełnij |

> **⚠️ `DataContext` obejmuje też atrybuty tego samego elementu.** `Visibility`, `IsReadOnly`, `RenderKey`
> i `CaptionHtml` na elemencie z własnym `DataContext="{new XExtender}"` liczą się już na extenderze —
> platforma dokłada `DataContext` elementu do ścieżki przed kontekstami rodziców. Warunek z danych
> wiersza stawiaj więc na rodzicu albo binduj przez extender (`{Wiersz.MaParametry}`). Objaw błędu:
> grupa z `Visibility="{MaParametry}"` obok `DataContext` extendera jest zawsze ukryta.

**`Renderable` vs `Visibility`.** `Renderable` jest liczone raz, przy budowie układu formularza, a
zbudowany układ jest cache'owany (odbudowuje się m.in. po zapisie konfiguracji, przy zmianie języka
i osobno dla klienta web i mobile). Element z `Renderable=false` zostaje **usunięty z drzewa**,
więc nie da się go potem pokazać — dlatego `Renderable` nadaje się wyłącznie do warunków
licencyjnych i środowiskowych, nigdy do warunków zależnych od danych. Do tych drugich służy
`Visibility`, liczone przy każdym przeliczeniu formularza.

**`RenderKey` i kolejność przeliczania** ([references/ELEMENTS.md](references/ELEMENTS.md#renderkey-i-kolejność-przeliczania)):
- Grupa z `RenderKey` jest przy zmianie klucza **tworzona od nowa** z definicji — widoczność jej
  elementów opisuj bindingiem `Visibility="{…}"`, nie ustawiaj jej w kodzie okna.
- Element zależny od widoczności zakładek (własny pasek zakładek, licznik) → `Class="LateCalculate"`,
  inaczej pokaże stan z poprzedniego żądania.

### Atrybut CaptionHtml

- Tekst etykiety (w formacie HTML)
- Wyrażenia bindowane: `{Właściwość}` → wartość automatycznie kodowana do HTML
- Wyrażenia HTML: `{WłaściwośćHtml}` → sufiks `Html` wyłącza kodowanie
- Podwójne klamry dla literałów: `{{` → `{`
- Alternatywa: `CaptionMarkdown` dla Markdown

**Specjalne przypadki w `Field`:**
- Brak atrybutu → automatyczna etykieta wyliczana na podstawie danych
- `CaptionHtml=" "` (spacja) → pusta etykieta (miejsce zachowane)
- `CaptionHtml=""` (pusty) → brak etykiety i miejsca

## Elementy kontenerowe

### Page - Zakładka

```xml
<Page CaptionHtml="Ogólne" DataContext="{DataSource}">
  <!-- zawartość zakładki -->
</Page>
```

| Atrybut | Opis |
|---------|------|
| `CaptionHtml` | Tytuł; może zawierać `/` do grupowania (np. `"Dokumenty/Faktury"`) |
| `DataContext` | Źródło danych; `{DataSource}` = obiekt edytowany |
| `Visibility` | Wyrażenie warunkowe widoczności (bindowalne) |
| `Renderable` | Liczone raz przy budowie układu — tylko dla warunków licencji/środowiska |
| `Key` | Skrót klawiaturowy |

### Group - Grupa pól

```xml
<Group CaptionHtml="Dane podstawowe" LabelWidth="20">
  <Field CaptionHtml="Kod" Width="20" EditValue="{Kod}" />
  <Field CaptionHtml="Nazwa" Width="*" EditValue="{Nazwa}" />
</Group>
```

`LabelWidth` ustawia szerokość etykiet dla wszystkich pól w grupie.

### Stack, Row, Flow - Układ elementów

```xml
<!-- Stack: układ pionowy (elementy jeden pod drugim) -->
<Stack LabelWidth="15">
  <Field CaptionHtml="Pole 1" EditValue="{Pole1}" />
</Stack>

<!-- Row: układ poziomy -->
<Row>
  <Field CaptionHtml="Kod" Width="20" EditValue="{Kod}" />
  <Gap Width="*" />  <!-- przesuwa kolejne elementy do prawej -->
  <Field CaptionHtml="Status" Width="15" EditValue="{Status}" />
</Row>

<!-- Flow: elementy od lewej do prawej z zawijaniem -->
<Flow Align="true">
  <Field CaptionHtml="Data od" Width="15" EditValue="{DataOd}" />
  <Field CaptionHtml="Data do" Width="15" EditValue="{DataDo}" />
</Flow>
```

### ★ Układ wielokolumnowy — szerokości ustawiaj przez `OuterWidth`

To najczęstsze źródło rozjeżdżonych formularzy. Zapamiętaj różnicę:

| Atrybut | Co obejmuje |
|---------|-------------|
| `Width` | **samo pole edycyjne**, bez etykiety |
| `LabelWidth` | samą etykietę |
| `OuterWidth` | **etykietę razem z polem** — czyli całą kolumnę |

W układzie wielokolumnowym o wyrównaniu kolumn decyduje `OuterWidth`. Gdy ustawisz tylko `Width`,
kolumny rozjadą się przy każdej różnicy w długości etykiet — bo etykieta dokłada się do szerokości
poza tym, co zadeklarowałeś.

Są dwa poprawne układy wielokolumnowe; oba wymagają **określonych szerokości kolumn**:

```xml
<!-- Kolumny jako Stack w Row — dla kolumn z wieloma polami -->
<Row>
  <Stack OuterWidth="40">
    <Field CaptionHtml="Sposób dostawy" OuterWidth="40" EditValue="{SposobDostawy}" />
    <Field CaptionHtml="Termin dostawy" OuterWidth="40" EditValue="{TerminDostawy}" />
  </Stack>
  <Gap Width="5" />
  <Stack OuterWidth="40">
    <Field CaptionHtml="Sposób zapłaty" OuterWidth="40" EditValue="{SposobZaplaty}" />
    <Field CaptionHtml="Termin zapłaty" OuterWidth="40" EditValue="{TerminZaplaty}" />
  </Stack>
</Row>

<!-- Field wprost w Row — dla pojedynczych wierszy z kilkoma polami -->
<Row>
  <Field CaptionHtml="Kod"  OuterWidth="30" EditValue="{Kod}" />
  <Field CaptionHtml="Data" OuterWidth="26" EditValue="{Data}" />
</Row>
```

> **⚠️ Czego unikać:** `<Stack>` **bez zadeklarowanej szerokości** z polami `Width="*"` w środku.
> Taki układ renderuje „kolumny" jedna na drugiej — etykiety i pola się nakładają. Problemem nie
> jest `Row` + `Stack` (to kanoniczny wzorzec dwukolumnowy), tylko brak szerokości kolumny.

> **⚠️ `OuterWidth` ≠ `LabelWidth` + `Width`.** Układ dokłada do etykiety odstęp (`LabelPaddingX`, 20 px
> w web i w WinForms), a pole z przyciskiem (data, lookup) ma jeszcze jego szerokość. Jednostka znaku jest
> dla etykiety i pola ta sama, więc winny jest odstęp, nie skala. Objaw: `<Row><Stack OuterWidth="33"
> LabelWidth="18">` z datami `Width="15"` i `Label Width="*"` obok — etykieta po prawej wchodzi pod
> pole daty. Gdy pola w kolumnie mają **stałe** `Width`, `Stack` nie potrzebuje szerokości — liczy ją
> z zawartości. `OuterWidth` dawaj z zapasem na odstęp tam, gdzie kolumny muszą mieć równą szerokość.

Po zbudowaniu układu wielokolumnowego **zawsze zweryfikuj go wizualnie** zrzutem ekranu —
[references/ux-design.md](references/ux-design.md).

### Zasada budowania zakładki

```xml
<Page CaptionHtml="Ogólne" DataContext="{DataSource}">
  <Group CaptionHtml="Dane podstawowe">
    <!-- pola pionowo -->
    <Field CaptionHtml="Kod" Width="20" EditValue="{Kod}" />
    <!-- lub wielokolumnowo — kolumny z OuterWidth (patrz sekcja o układzie wielokolumnowym): -->
    <Row>
      <Field CaptionHtml="Data" OuterWidth="26" EditValue="{Data}" />
      <Field CaptionHtml="Status" OuterWidth="28" EditValue="{Status}" />
    </Row>
  </Group>
  <Group CaptionHtml="Pozycje">
    <Grid Width="*" Height="*" EditValue="{Pozycje}" IsToolbarVisible="true">
      <Field CaptionHtml="Nazwa" Width="30" EditValue="{Nazwa}" />
    </Grid>
  </Group>
</Page>
```

> **Szerokość kolumn w `Grid`.** `Width="*"` działa na **kontenerach** (`Grid`, `Group`, `Stack`),
> ale **kolumny listy** (`Field` wprost w `Grid`) muszą mieć **stałą** szerokość w znakach —
> wartość nieliczbowa jest po cichu ignorowana. Szczegóły i pozostałe atrybuty listy:
> [references/collections-grids.md](references/collections-grids.md).

## Elementy pól i kontrolek

### Field - Pole edycyjne

Jest generowany **dynamicznie** — typ właściwości decyduje o kontrolce (int → liczba, bool → checkbox, typ Sonety → lookup).

```xml
<Field CaptionHtml="Nazwa pola" Width="20" EditValue="{Właściwość}"
       Important="true" IsReadOnly="{Warunek}" />
```

| Atrybut | Opis |
|---------|------|
| `EditValue` | **Wymagany**. Binding do właściwości: `{Właściwość}` lub `{new Ext.Właściwość}` |
| `CaptionHtml` | Etykieta pola |
| `Width` | Szerokość samego pola edycyjnego (`*` = wypełnij) |
| `OuterWidth` | Szerokość etykiety razem z polem — używaj do wyrównywania kolumn |
| `Height` | Wysokość — **niepusta wartość włącza tryb wieloliniowy**, patrz niżej |
| `Important` | `true` — pole oznaczone jako ważne (wyróżnione w widoku) |
| `IsReadOnly` | Warunek tylko do odczytu (bindowalne) — **zwykle zbędny**, patrz niżej |
| `Format` | Formatowanie w standardzie .NET: `N2`, `d`, `C` |
| `Footer` | Agregacja w stopce listy: `Sum`, `Count`, `Average`, `Min`, `Max`, `None`; domyślnie `Auto` — patrz niżej |
| `CheckedValue` | Wartość dla RadioButton — **zawsze przełącza edytor na radio**, patrz niżej |
| `Class` | Klasy stylów |

**`Footer` — domyślnie `Auto`, nie `None`.** `Auto` sumuje
kolumny typów `int`/`long`/`short`/`byte`/`decimal`/`double` i `ISumable` (`Currency`, `Percent`,
`Quantity`, `Time`…), resztę pomija. Wiersz sum jest domyślnie wyłączony (`Grid SumType="None"`),
włącza go użytkownik. `Footer="None"` ma więc sens:
- na kolumnie **liczbowej**, której suma nic nie znaczy (`Lp`, rok, kurs, licznik) — bez tego WinForms
  pokaże przycisk Σ i zsumuje kolumnę;
- na **wszystkich** kolumnach listy głównej (viewform), jeśli w kliencie web ma zniknąć „Lista → Sumuj”:
  web sprawdza dosłownie `Footer != None`, więc `Auto` na kolumnie
  tekstowej też włącza tę pozycję, choć suma wyjdzie pusta.

Na kolumnie tekstowej, daty, enuma czy referencji w gridzie na pageform atrybut nic nie zmienia.

**Kiedy NIE dodawać `IsReadOnly`.** Tryb tylko-do-odczytu jest wyliczany automatycznie — nie
dokładaj `IsReadOnly="true"`, gdy pole i tak ma być nieedytowalne z jednego z poniższych powodów:
- **property bez settera** (tylko `get`) — np. pole `readonly`/selektor z definicji danych lub
  property kalkulowana — jest read-only z definicji (definicję pól tabeli opisuje skill
  **`/soneta:business-xml`**, table-reference.md);
- **prawa do obiektu biznesowego** — brak prawa zapisu blokuje edycję automatycznie;
- **metoda `IsReadOnlyX()`** obok property `X` w klasie biznesowej — zwraca warunek, czy edytor ma
  być zablokowany (to preferowany sposób sterowania read-only, bo logika zostaje przy danych).

`IsReadOnly` na `Field` stosuj **tylko** gdy chcesz **nadpisać** ten standardowy mechanizm
(np. zablokować w UI property, która ma setter i nie jest objęta `IsReadOnlyX()`).

> **Kiedy platforma uznaje pole za read-only:** pole jest
> read-only, gdy `descriptor.IsReadOnly` (brak settera, także kolumna `readonly` z business.xml i ścieżka
> kończąca się na takiej property), gdy rodzic z bindingu jest read-only (`IsReadOnly()` obiektu), albo gdy
> `IsReadOnly<X>()` zwraca `true`. `IsReadOnly="true"` na `Group` tylko propaguje to samo na dzieci. Kolumny
> `Grid` bez `EditInPlace` i tak nie edytują — atrybut na nich jest martwy. W gridzie z `EditInPlace` klient
> web liczy edytowalność kolumny z tego samego akcesora, więc konwencja `IsReadOnly<X>()` działa i tam;
> ścieżka WinForms dla gridu w miejscu niesprawdzona.

### ★ Metody sterujące obok property — konwencja nazewnicza

`IsReadOnlyX()` to jedna z rodziny metod, których silnik szuka **po nazwie**, obok property `X`.
Wszystkie są bezparametrowe i publiczne:

| Metoda | Do czego |
|--------|----------|
| `IsReadOnly<X>()` | blokada edycji pola |
| `IsReadOnly()` (bez nazwy pola) | blokada edycji całego obiektu |
| `IsVisible<X>()` | **widoczność pola** |
| `GetList<X>()` | lista dozwolonych wartości (combo, lookup) |
| `GetAppearance<X>()` | formatowanie warunkowe wyliczane w kodzie |
| `IsRequired<X>()` | pole wymagane |
| `GetLocalized<X>()` | wartość zlokalizowana |

Zaletą tych metod jest to, że logika zostaje przy danych i działa w każdym formularzu, który
pokazuje to pole — nie trzeba jej powtarzać w XML.

> **⚠️ `GetList<X>()` NIE robi comboboxa z pola `int` (ani innego typu z własnym edytorem).**
> Platforma najpierw szuka edytora
> przypisanego do **typu** (`int` ma swój), a `GetList` bierze pod uwagę dopiero, gdy żadnego nie
> znajdzie — wtedy daje `ComboBox`. Objaw: lista istnieje, a pole jest zwykłą liczbą. Lekarstwo:
> `[ControlEdit(ControlEditKind.ComboBox)]` na property; dla kolumny z business.xml
> `<attribute>ControlEdit(ControlEditKind.ComboBox)</attribute>` w `<col>` (generator przepisuje
> atrybut do `*.business.cs`). Atrybut nie zmienia struktury bazy — konwersja zbędna.

> **Którą `lookupform` bierze pole.** Nazwą jest `ViewInfo.ResourceName` listy wyboru, a gdy jest
> pusta — **nazwa tabeli**; brak `{nazwa}.lookupform.xml` = `{nazwa}.viewform.xml`. Pusta jest m.in.
> wtedy, gdy `GetList<X>()` zwraca tablicę wierszy. Skutek: plik `Waluty.lookupform.xml` w dodatku zmienia
> wybór waluty **w całym programie**.
> Własna lista dla jednego pola: `GetList<X>()` zwraca `LookupInfo`, a jego element dostaje
> `ViewInfoType` klasy `ViewInfo` z własnym `ResourceName`.
> **Źródłem musi być `View`/`SubTable`, nie tablica wierszy.** WinForms przy `ViewInfoType` bierze tabelę
> z widoku, sam tworzy widok z jej nazwy i dokłada **warunek** widoku źródła — tablica daje `table == null`
> i `NullReferenceException` przy otwarciu listy. Zawężenie do wybranych wierszy:
> `widok.Condition &= new FieldCondition.In("ID", ids)` (pusta lista = `1=0`); `FilterCondition`
> WinForms w tej ścieżce gubi. Taki `ViewInfo` nie ustawia `NewRowTable`, więc lista nie ma „Nowy”.
> Gdy `GetList` jest w module biznesowym, a `ViewInfo` w `.UI`, pole wiąże się przez extender
> (`{new XExtender.Pole}`). *Do potwierdzenia na żywo:* pole wielokrotnego wyboru (`Wiersz[]`)
> z takim lookupem w obu klientach.

> **⚠️ Pułapka:** `IsVisible<X>()` działa **tylko wtedy, gdy element nie ma atrybutu `Visibility`
> w XML**. Atrybut ma pierwszeństwo i po cichu wyłącza konwencję — pole będzie widoczne mimo
> metody zwracającej `false`. Wybierz jedno: albo metodę przy property, albo `Visibility` w XML.

> **`IsVisible<X>()` może zwracać `ElementVisibility`, nie tylko `bool`.** Wynik przechodzi przez
> konwersję do `ElementVisibility`: `bool`
> daje `Visible`/**`Collapsed`** (pole traci miejsce), a `ElementVisibility.Hidden` ukrywa pole
> **z zachowaniem miejsca**. To jedyny sposób, by w wierszach listy budowanej szablonem schować
> komórkę bez rozjechania kolumn. Oba klienty pytają o to tak samo, gdy pole nie ma `Visibility`.
> Wewnątrz `Grid` konwencja nie działa.

> **⚠️ Konwencja NIE obejmuje `Command`.** Punktem zaczepienia wyszukiwania `IsReadOnly<X>()` jest
> **property z bindingu `EditValue`**. `Command` nie ma `EditValue`, więc nie ma akcesora — nazwa
> z `MethodName` **nie jest** dopasowywana do żadnej metody `IsReadOnly<MethodName>()`. Dostępność
> Commanda wynika tylko z: atrybutu `IsReadOnly` (literał albo binding), odziedziczonego read-only
> rodzica, a dla metod workerowych z `ActionMode.Disabled/Hidden`. Przycisk sterowany
> logiką wymaga więc jawnego `IsReadOnly="{...}"` w XML.

> **Binding może wywołać metodę:** segment ścieżki zakończony `()` tworzy akcesor metody, np. `IsReadOnly="{IsReadOnlyUsun()}"` — bezparametrową
> metodę publiczną można bindować tak samo jak property.

### ★ `[Accessor(AutoChange = true)]` dla property spoza rekordu

Gdy `EditValue` wskazuje property pomocniczą, której ustawienie **nie zmienia obiektu sesyjnego**
(property na klasie parametrów, extenderze albo obiekcie sterującym oknem), oznacz ją atrybutem
`[Accessor(AutoChange = true)]`. Bez tego formularz nie odświeży pól zależnych po zmianie wartości
— zmiana „nie zostanie zauważona", bo nie przeszła przez sesję.

```csharp
[Accessor(AutoChange = true)]
public string WybranaOpcja { get; set; }
```

Alternatywa dla bardziej złożonych przypadków: `Session.InvokeChanged()` / `Context.InvokeChanged()`
w setterze. Szczegóły — skill **`/soneta:programming`** (contextbase.md, viewinfo.md).

### RadioButton, przełącznik i lista wielokrotnego wyboru

**RadioButton** — pola z tym samym `EditValue` i różnymi `CheckedValue`:
```xml
<Field Width="15" CaptionHtml="Towar" EditValue="{Typ}" CheckedValue="Towar" />
<Field Width="15" CaptionHtml="Usługa" EditValue="{Typ}" CheckedValue="Usługa" />
```

Typ property po drugiej stronie może być:
- **`string`** — porównanie tekstowe, jak wyżej;
- **`enum`** — `CheckedValue` to nazwa wartości (`CheckedValue="Towar"`) albo jej numer
  (`CheckedValue="2"`);
- **`bool`** — `CheckedValue="true"` / `"false"` (akceptowane też `"1"` / `"0"`); tak buduje się
  parę radiów „Tak/Nie" nad jednym polem logicznym.

> **⚠️ `CheckedValue` nigdy nie daje checkboxa.** Samo jego ustawienie przełącza edytor na radio,
> a razem z `Class="CheckButtonEdit"` — na przycisk-przełącznik. **Nie da się nim zbudować listy
> wielokrotnego wyboru.** Do tego służą wzorce niżej.

**Lista wielokrotnego wyboru** — trzy drogi, zależnie od długości listy:

1. **Pojedyncze checkboxy** — pole `bool` na elemencie kolekcji, bindowane indeksem, **bez**
   `CheckedValue`. Dla krótkiej listy o znanej długości:
   ```xml
   <Field CaptionHtml="{Opcje[0].Nazwa}" EditValue="{Opcje[0].Zaznaczona}" />
   <Field CaptionHtml="{Opcje[1].Nazwa}" EditValue="{Opcje[1].Zaznaczona}" />
   ```
   Składnię indeksowania opisuje [references/dynamic-forms.md](references/dynamic-forms.md).
2. **Grid z kolumną `bool`** i `EditInPlace="true"` — dla długiej listy, bo dochodzi sortowanie i
   filtrowanie. Kolekcja nie musi składać się z obiektów biznesowych; wystarczą zwykłe obiekty
   z property `bool`:
   ```xml
   <Grid Width="*" Height="*" EditValue="{Opcje}" EditInPlace="true"
         NewButton="None" EditButton="None" RemoveButton="None">
     <Field CaptionHtml="Nazwa"   Width="40" EditValue="{Nazwa}" IsReadOnly="true" />
     <Field CaptionHtml="Wybrana" Width="10" EditValue="{Zaznaczona}" />
   </Grid>
   ```
3. **`SelectedValue`** — zaznaczanie wierszy gridu ([references/collections-grids.md](references/collections-grids.md)).
   Najmniej kodu, ale zaznaczenie gubi się przy przeładowaniu listy i trudniej ustawić je z kodu
   niż zwykłe pole `bool`.

> **⚠️ Enum `[Flags]` nie ma edytora wielokrotnego wyboru — w żadnym kliencie.** Pole enum to zawsze
> lista jednokrotnego wyboru z `Enum.GetValues` (albo z `GetList…`), w WinForms i w web. Kombinacji bitów nie da się kliknąć. ORM zapisze ją bez sprzeciwu (kolumna enum to
> `int`, `Enum.IsDefined` nie jest sprawdzane), więc kolumna `[Flags]` w business.xml działa. W UI pokazuje
> się ją jako kilka pól `bool` (wzorzec 1/2 wyżej) — property na wierszu z getterem `HasFlag` i setterem
> zapalającym/gaszącym bit; samego pola enum nie wystawia się na formularzu.

**Pole wieloliniowe (memo).** Wieloliniowy edytor tekstu to zwykły `Field` z `Height="N"`
(liczba wierszy). **Tryb wieloliniowy włącza sam fakt podania `Height`** — dowolna niepusta
wartość (`"4"`, `"250px"`, `"*"`) wystarczy; `Width` nie ma z tym nic wspólnego, choć zwykle daje
się `Width="*"`, żeby pole zajęło całą szerokość. Działa dla property typu `string`; jeśli
property ma własny typ edytora (przez `Class` albo atrybut edytora w kodzie), on ma pierwszeństwo.
Aby zrobić panel podglądu tylko-do-odczytu (np. tekst zbudowany w kodzie), dodaj
`IsReadOnly="true"` albo zwiąż go z property bez settera — nie potrzeba `Class` ani specjalnego
edytora:
```xml
<Field CaptionHtml="Podgląd" Width="*" Height="8" IsReadOnly="true" EditValue="{TekstPodgladu}" />
```

### Label, Gap, Command, Include

```xml
<Label CaptionHtml="Tekst informacyjny" Width="30" />
<Gap Width="*" />   <!-- wypełniacz; pusty na końcu wiersza nic nie zmienia -->

<Command CaptionHtml="Zapisz" MethodName="Zapisz"
         DataContext="{new MojExtender}" Visibility="{IsVisible}"
         CommandStyle="Important" Key="F5" />

<!-- Dołączenie pliku form.xml -->
<Include Source="Adres.form.xml" DataContext="{Adres}" />
<!-- Dynamiczny element z kodu C# -->
<Include Source="{DynamicznyFormularz}" />
```

`Include` bez `Suffix` dokleja do nazw elementów `__incN` — element szukany po nazwie
(np. `Bar Name="CaptionBar"`) wymaga `Suffix=""` ([references/ELEMENTS.md](references/ELEMENTS.md#include)).

`Command` wywołuje metodę (`MethodName`) lub otwiera obiekt (`OpenMethodName`) z kontekstu —
zwykle z extendera/workera. Co taka akcja zwraca (action result: zamknięcie okna, otwarcie
formularza, komunikat) opisuje skill **`/soneta:programming`** (action-result.md, worker-extender.md).

> **⚠️ `Label` wielowierszowa musi mieć `Height`, a `Height` nie jest bindowalne.** Klient desktopowy
> nie dopasowuje wysokości etykiety do tekstu: bez `Height` rysuje jeden wiersz i ucina resztę
> (`Class="MultilineLabel"` tego nie zmienia). `Height` czyta tylko literał liczbowy albo px
> więc `Height="{Wysokosc}"` nic nie da. Sztywna wartość
> dla najdłuższego wariantu tekstu zostawia pustą przestrzeń przy krótszym. Etykietę o wysokości
> zależnej od tekstu daje pusty kontener z `RenderMethodName` i `RenderKey` spiętym z tekstem; metoda
> liczy wiersze (z zapasem na zawijanie linii dłuższych niż okno) i tworzy `LabelElement`:
> ```xml
> <Stack Width="*" RenderMethodName="RenderOstrzezenie" RenderKey="{Ostrzezenie}" />
> ```
> ```csharp
> public void RenderOstrzezenie(UIElement element) {
>     var kontener = (ContainerElement)element;
>     kontener.Elements.Clear();
>     var etykieta = new LabelElement { CaptionHtml = Ostrzezenie.HtmlEncode().HtmlEncodeNewLine(),
>                                       Width = "*", Height = Wiersze(Ostrzezenie).ToString() };
>     etykieta.AddClass(UIClass.InfoLabel);
>     etykieta.AddClass(UIClass.MultilineLabel);
>     kontener.Elements.Add(etykieta);
> }
> ```
> `Math` w takim kodzie pisz jako `System.Math`, bo `Soneta.Tools` ma własną klasę `Math` (CS0104).
> Układ dynamiczny i cache układu — [references/dynamic-forms.md](references/dynamic-forms.md).

### Grid — listy i kolekcje

Element listowy zasilany kolekcją lub `ViewInfo`:

```xml
<Grid Width="*" Height="*" EditValue="{Pozycje}" IsToolbarVisible="true">
  <Field CaptionHtml="Kod" Width="15" EditValue="{Kod}" />
  <Field CaptionHtml="Ilość" Width="10" EditValue="{Ilosc}" Footer="Sum" />
</Grid>
```

Komplet atrybutów, edycja w miejscu, `SelectedValue`/`FocusedValue`, listy sterowane kodem
(`ViewInfo`) i pasek filtra `Flow Class="DataBar"` —
[references/collections-grids.md](references/collections-grids.md).

## Atrybut Class — najważniejsze wartości

> Nieznana wartość `Class` = błąd wczytania formularza. Część klas działa tylko w web albo tylko
> w WinForms, część nie ma żadnego efektu — [references/ELEMENTS.md](references/ELEMENTS.md#pułapki-atrybutu-class).

**Style etykiet:** `BoldLabel` (w web tylko na `Label`), `CenterLabel`, `RightLabel`, `WarningLabel`, `InfoLabel`

**Style czcionek:** `BoldFont`, `LargeFont`, `GreenFont`, `RedFont`

**Typy edytorów:** `PasswordEdit`, `RichEdit`, `ImageEdit`, `HyperlinkEdit`, `EmailEdit`, `PhoneEdit`, `ColorEdit`, `ProgressEdit`, `RatingEdit`, `FileEdit`

**Zachowania kontenerów:** `Collapsable`, `Expandable`, `Expanded`, `Scrollable`, `FirstResponder`

**Przyciski:** `MainCommand`, `SplitCommand`, `CommandIco`, `CommandIcoText`; rozmiar `SmallSize`/`NormalSize`/`LargeSize` (tylko `Command`)

**Wyrównanie:** `LeftAlign`, `RightAlign`, `TextRight`

**Pozycjonowanie:** `GroupItem` — w `Group` **pierwsze** dziecko trafia do linii nagłówka grupy;
w `Flow` pierwszy widoczny `GroupItem` dokuje się w prawym górnym rogu
([references/ELEMENTS.md](references/ELEMENTS.md#flow))

**Późne obliczanie:** `LateCalculate` — element liczony po zakładkach (patrz `RenderKey` wyżej)

**Etykiety:** `LabelLeft` (domyślne na formularzach), `LabelTop` — patrz
[references/ux-design.md](references/ux-design.md)

> Pełna lista Class: [references/ELEMENTS.md](references/ELEMENTS.md)

## Appearance - Warunkowe formatowanie

```xml
<Field EditValue="{Saldo}">
  <Appearance Condition="{?Saldo&lt;0}" ForeColor="Red" FontBold="true" />
  <Appearance Condition="{?Saldo&gt;1000}" BackColor="LightGreen" />
</Field>
```

Składnia `Condition` może używać nawiasów kwadratowych gdy nazwa pola zawiera spacje lub operator porównania wymaga jawnego typu:
```xml
<Appearance Condition="{?[Typ] = 'usługa'}" ForeColor="#800080" />
```

Warunek `Appearance.Condition` to ta sama składnia co RowCondition w `Visibility`
([references/binding.md](references/binding.md)) — jego odpowiednikiem po stronie kodu jest
`Expression<Predicate<TRow>>`; patrz skill **`/soneta:programming`** (rowcondition.md).

### ★ Kolorowanie **wierszy** listy — cztery rzeczy, które trzeba wiedzieć

`Appearance` wstawiony wprost w `Grid` (przed `Field`ami) koloruje **cały wiersz**.

**1. Klamry muszą mieć postać `{?...}`.** To nie jest kosmetyka — WinForms bierze warunek
wyłącznie z tego wzorca (musi zaczynać się od `{?`). Zapis `{Zatwierdzony}` zostawia
pusty `ConditionString`, a **pusty warunek znaczy „zawsze"** więc reguła
po cichu pomaluje **wszystkie** wiersze. HTML czyta ten sam atrybut jako ścieżkę accessora, więc tam `{Zatwierdzony}` „działa" — i właśnie dlatego rozjazd jest groźny:
wygląda dobrze w jednym kliencie, psuje drugi.

**2. Property wyliczane działają — kolumna nie jest wymagana.** Warunek czyta wartość zwykłym
accessorem, nie SQL-em. Dodatkowo **samo `[Pole]` bez operatora** kompiluje
się do warunku logicznego, a `not`/`!` jest obsługiwane.
Dlatego stan obiektu opłaca się wyrazić property w klasie biznesowej i pytać o niego wprost:

```xml
<Appearance Condition="{?[Zatwierdzony]}" BackColor="#A8D8A8" ForeColor="#111111" />
<Appearance Condition="{?[Anulowany]}"    BackColor="#B0B0B0" ForeColor="#111111" />
```

To czytelniejsze i odporniejsze niż odtwarzanie stanu z kolumn (`[Bufor] = False and [Stan] = 2`),
bo znaczenie zostaje w kodzie — w jednym miejscu, gdzie da się je przetestować i zmienić.

**3. Kolejność reguł rozstrzyga, ale w obu klientach inaczej się do tego dochodzi.** HTML
iteruje reguły **od końca** i nadpisuje, WinForms idzie **od początku**
i bierze pierwsze trafienie osobno dla koloru tekstu i tła. Efekt
wychodzi ten sam — wygrywa **pierwsza** reguła w pliku — ale najbezpieczniej pisać warunki
**rozłączne**, wtedy kolejność w ogóle nie ma znaczenia.

**4. Kolory: unikaj czystej czerni i bieli, a pastele dawkuj mocniej.** Konwersja koloru
na tekst idzie przez `ColorTranslator.ToHtml`, więc `#000000` wraca jako **nazwa** `"Black"`
(analogicznie `"White"`) — a taki kolor nie zostaje nałożony; `#111111` zamiast `#000000` załatwia
sprawę. Osobno: klient webowy nakłada tło wiersza **z kryciem 0.4 albo 0.6** (na przemian dla
wierszy parzystych i nieparzystych) — sprawdzone w przeglądarce, wiersz dostaje
`background-color: rgba(240,240,240,0.4)`. Pastelowe `#F0F0F0` daje po zmieszaniu z białym tłem
~`#F6F6F6`, czyli **nie widać nic**. Dobieraj odcień tak, żeby docelowy był dopiero **wynik**
zmieszania.

> Gdy kolor „nie działa”, a reguły wyglądają poprawnie, sprawdź w DOM przeglądarki `style` wiersza:
> `document.querySelectorAll('[class*="grid-row"]')` i `getAttribute('style')`.

### Tło **kolumny** (`Appearance` w `Field` gridu) a pasy wierszy

- **Bez `Condition` = zawsze**, w obu klientach.
- **WinForms kładzie kolor pełny i ZASTĘPUJE pas wiersza** — kolumna wychodzi jednolitą, mocną
  plamą. Web nakłada na komórkę to samo krycie co na wiersz (0.6/0.4), więc tam pasy przebijają same.
- Żeby kolumna „miała pasy” w WinForms, potrzebne są **dwie reguły po parzystości wiersza**
  (property `bool` na obiekcie wiersza, `{?[Parzysty]}` / `{?![Parzysty]}` — w kodzie C# `!`, nie
  `not`: słowo w literale wywołuje błąd analizatora tłumaczeń SO0001/SO0006) i dwa odcienie
  o jasności zbliżonej do pasów. Fazy obu klientów są zgodne — **pierwszy wiersz jest jasny**
  (w WinForms jasna skórka daje pierwszemu wierszowi 252,252,252, a drugiemu 237,237,237; w web `.odd`
  = biały, `.even` = `#E6E7E7`); dotyczy listy bez sortowania przez użytkownika. Stałe kolory nie znają skórki ciemnej.

## Powiązane skille — gdzie szukać strony kodu

Form.xml opisuje **prezentację**; logikę i dane opisują skille obok. Mapa pojęcie → artykuł:

| Pojęcie w form.xml | Strona kodu / danych |
|---|---|
| `Visibility="{?...}"`, `Appearance.Condition` | skill `/soneta:programming` — rowcondition.md (`Expression<Predicate<TRow>>`) |
| `Grid EditValue="{...View}"` (ViewInfo) | skill `/soneta:programming` — viewinfo.md |
| `Flow Class="DataBar"`, `{XParams.Pole}` | skill `/soneta:programming` — contextbase.md, context.md |
| `{Features.NazwaCechy}`, `VisibleFeatures` | skill `/soneta:programming` — features.md |
| `{Workers.Alias.Pole}`, `{new Extender.Pole}` | skill `/soneta:programming` — worker-extender.md |
| `Command MethodName`/`OpenMethodName` | skill `/soneta:programming` — action-result.md, worker-extender.md |
| pole `readonly`/selektor, definicja pól | skill `/soneta:business-xml` — table-reference.md |
| odczyt zakładek i pól z DLL (bez źródeł) | skill `/soneta:programming` — scan-forms.md |
| wizualna weryfikacja wyglądu formularza na żywo (zrzut ekranu) | skill `/soneta:programming` — `buscall-live-testing.md` (składnia `buscall` w `/soneta:tools`) |
