## Zaawansowane Cechy

Po raz pierwszy omówiliśmy cechy w sekcji ["Definiowanie Wspólnego Zachowania za
Pomocą Cech"][traits]<!-- ignore --> w Rozdziale 10, ale nie omówiliśmy bardziej
zaawansowanych szczegółów. Teraz, gdy wiesz więcej o Rust, możemy zagłębić się
w szczegóły.

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-placeholder-types-in-trait-definitions-with-associated-types"></a>
<a id="associated-types"></a>

### Definiowanie Cech z Typami Powiązanymi

_Typy powiązane_ łączą symbol zastępczy typu z cechą tak, że definicje metod
cechy mogą używać tych symboli zastępczych typów w swoich sygnaturach.
Implementator cechy określi konkretny typ, który ma być użyty zamiast symbolu
zastępczego typu dla konkretnej implementacji. W ten sposób możemy zdefiniować
cechę, która używa pewnych typów bez potrzeby dokładnego wiedzenia, czym te typy
są, dopóki cecha nie zostanie zaimplementowana.

Opisaliśmy większość zaawansowanych funkcji w tym rozdziale jako rzadko
potrzebne. Typy powiązane są gdzieś pośrodku: są używane rzadziej niż funkcje
wyjaśnione w reszcie książki, ale częściej niż wiele innych funkcji omówionych w
tym rozdziale.

Jednym z przykładów cechy z typem powiązanym jest cecha `Iterator`, którą
dostarcza biblioteka standardowa. Typ powiązany nazywa się `Item` i zastępuje
typ wartości, po których iteruje typ implementujący cechę `Iterator`. Definicja
cechy `Iterator` jest pokazana w Listingu 20-13.

<Listing number="20-13" caption="Definicja cechy `Iterator`, która ma typ powiązany `Item`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-13/src/lib.rs}}
```

</Listing>

Typ `Item` jest symbolem zastępczym, a definicja metody `next` pokazuje, że
zwróci wartości typu `Option<Self::Item>`. Implementatorzy cechy `Iterator`
określą konkretny typ dla `Item`, a metoda `next` zwróci `Option` zawierający
wartość tego konkretnego typu.

Typy powiązane mogą wydawać się podobną koncepcją do generyków, ponieważ te
ostatnie pozwalają nam zdefiniować funkcję bez określania, jakie typy może
obsługiwać. Aby zbadać różnicę między tymi dwoma koncepcjami, przyjrzymy się
implementacji cechy `Iterator` na typie o nazwie `Counter`, który określa, że
typ `Item` to `u32`:

<Listing file-name="src/lib.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-22-iterator-on-counter/src/lib.rs:ch19}}
```

</Listing>

Ta składnia wydaje się porównywalna do składni generyków. Więc dlaczego nie
zdefiniować cechy `Iterator` z generykami, jak pokazano w Listingu 20-14?

<Listing number="20-14" caption="Hipotetyczna definicja cechy `Iterator` używająca generyków">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-14/src/lib.rs}}
```

</Listing>

Różnica polega na tym, że używając generyków, jak w Listingu 20-14, musimy
adnotować typy w każdej implementacji; ponieważ możemy również zaimplementować
`Iterator<String> for Counter` lub jakikolwiek inny typ, moglibyśmy mieć wiele
implementacji `Iterator` dla `Counter`. Innymi słowy, gdy cecha ma parametr
generyczny, może być zaimplementowana dla typu wiele razy, zmieniając konkretne
typy parametrów typu generycznego za każdym razem. Gdy używamy metody `next` na
`Counter`, musielibyśmy dostarczyć adnotacje typu, aby wskazać, której
implementacji `Iterator` chcemy użyć.

Z typami powiązanymi nie musimy adnotować typów, ponieważ nie możemy
zaimplementować cechy na typie wiele razy. W Listingu 20-13 z definicją, która
używa typów powiązanych, możemy wybrać, czym będzie typ `Item` tylko raz,
ponieważ może być tylko jeden `impl Iterator for Counter`. Nie musimy określać,
że chcemy iteratora wartości `u32` wszędzie tam, gdzie wywołujemy `next` na
`Counter`.

Typy powiązane stają się również częścią kontraktu cechy: implementatorzy cechy
muszą dostarczyć typ, który zastąpi symbol zastępczy typu powiązanego. Typy
powiązane często mają nazwę, która opisuje, jak typ będzie używany, a
dokumentowanie typu powiązanego w dokumentacji API jest dobrą praktyką.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-generic-type-parameters-and-operator-overloading"></a>

### Użycie Domyślnych Parametrów Generycznych i Przeciążanie Operatorów

Gdy używamy parametrów typu generycznego, możemy określić domyślny konkretny typ
dla typu generycznego. To eliminuje potrzebę, aby implementatorzy cechy określali
konkretny typ, jeśli domyślny typ działa. Określasz domyślny typ podczas
deklarowania typu generycznego za pomocą składni `<PlaceholderType=ConcreteType>`.

Świetnym przykładem sytuacji, w której ta technika jest przydatna, jest
_przeciążanie operatorów_, w którym dostosowujesz zachowanie operatora (takiego
jak `+`) w konkretnych sytuacjach.

Rust nie pozwala tworzyć własnych operatorów ani przeciążać dowolnych operatorów.
Ale możesz przeciążać operacje i odpowiadające im cechy wymienione w `std::ops`,
implementując cechy powiązane z operatorem. Na przykład w Listingu 20-15
przeciążamy operator `+`, aby dodać dwie instancje `Point` razem. Robimy to,
implementując cechę `Add` na strukturze `Point`.

<Listing number="20-15" file-name="src/main.rs" caption="Implementacja cechy `Add`, aby przeciążyć operator `+` dla instancji `Point`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-15/src/main.rs}}
```

</Listing>

Metoda `add` dodaje wartości `x` dwóch instancji `Point` i wartości `y` dwóch
instancji `Point`, aby utworzyć nowy `Point`. Cecha `Add` ma typ powiązany o
nazwie `Output`, który określa typ zwracany z metody `add`.

Domyślny typ generyczny w tym kodzie znajduje się w cesze `Add`. Oto jej
definicja:

```rust
trait Add<Rhs=Self> {
    type Output;

    fn add(self, rhs: Rhs) -> Self::Output;
}
```

Ten kod powinien wyglądać ogólnie znajomo: cecha z jedną metodą i typem
powiązanym. Nową częścią jest `Rhs=Self`: ta składnia nazywa się _domyślnymi
parametrami typu_. Parametr typu generycznego `Rhs` (skrót od "right-hand side")
definiuje typ parametru `rhs` w metodzie `add`. Jeśli nie określimy konkretnego
typu dla `Rhs`, gdy implementujemy cechę `Add`, typ `Rhs` będzie domyślnie
`Self`, który będzie typem, na którym implementujemy `Add`.

Gdy zaimplementowaliśmy `Add` dla `Point`, użyliśmy domyślnego dla `Rhs`,
ponieważ chcieliśmy dodać dwie instancje `Point`. Przyjrzyjmy się przykładowi
implementacji cechy `Add`, w którym chcemy dostosować typ `Rhs` zamiast używać
domyślnego.

Mamy dwie struktury, `Millimeters` i `Meters`, przechowujące wartości w różnych
jednostkach. To cienkie opakowywanie istniejącego typu w inną strukturę jest
znane jako _wzorzec newtype_, który opisujemy bardziej szczegółowo w sekcji
["Implementacja Zewnętrznych Cech za Pomocą Wzorca Newtype"][newtype]<!-- ignore
-->. Chcemy dodać wartości w milimetrach do wartości w metrach i mieć
implementację `Add`, która wykonuje konwersję poprawnie. Możemy zaimplementować
`Add` dla `Millimeters` z `Meters` jako `Rhs`, jak pokazano w Listingu 20-16.

<Listing number="20-16" file-name="src/lib.rs" caption="Implementacja cechy `Add` na `Millimeters`, aby dodać `Millimeters` i `Meters`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-16/src/lib.rs}}
```

</Listing>

Aby dodać `Millimeters` i `Meters`, określamy `impl Add<Meters>`, aby ustawić
wartość parametru typu `Rhs` zamiast używać domyślnego `Self`.

Będziesz używać domyślnych parametrów typu na dwa główne sposoby:

1. Aby rozszerzyć typ bez łamania istniejącego kodu
2. Aby umożliwić dostosowanie w konkretnych przypadkach, których większość
   użytkowników nie będzie potrzebować

Cecha `Add` biblioteki standardowej jest przykładem drugiego celu: zazwyczaj
dodasz dwa podobne typy, ale cecha `Add` zapewnia możliwość dostosowania poza
tym. Użycie domyślnego parametru typu w definicji cechy `Add` oznacza, że nie
musisz określać dodatkowego parametru przez większość czasu. Innymi słowy,
odrobina szablonowego kodu implementacji nie jest potrzebna, co ułatwia użycie
cechy.

Pierwszy cel jest podobny do drugiego, ale w odwrotnej kolejności: jeśli chcesz
dodać parametr typu do istniejącej cechy, możesz nadać mu domyślną wartość, aby
umożliwić rozszerzenie funkcjonalności cechy bez łamania istniejącego kodu
implementacji.

<!-- Old headings. Do not remove or links may break. -->

<a id="fully-qualified-syntax-for-disambiguation-calling-methods-with-the-same-name"></a>
<a id="disambiguating-between-methods-with-the-same-name"></a>

### Rozróżnianie Między Metodami o Identycznych Nazwach

Nic w Rust nie zapobiega temu, aby cecha miała metodę o tej samej nazwie co
metoda innej cechy, ani Rust nie zapobiega implementacji obu cech na jednym
typie. Możliwe jest również zaimplementowanie metody bezpośrednio na typie o tej
samej nazwie co metody z cech.

Wywołując metody o tej samej nazwie, musisz powiedzieć Rustowi, której chcesz
użyć. Rozważ kod w Listingu 20-17, gdzie zdefiniowaliśmy dwie cechy, `Pilot` i
`Wizard`, które obie mają metodę o nazwie `fly`. Następnie implementujemy obie
cechy na typie `Human`, który już ma zaimplementowaną metodę o nazwie `fly`.
Każda metoda `fly` robi coś innego.

<Listing number="20-17" file-name="src/main.rs" caption="Dwie cechy są zdefiniowane, aby mieć metodę `fly` i są zaimplementowane na typie `Human`, a metoda `fly` jest zaimplementowana bezpośrednio na `Human`.">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-17/src/main.rs:here}}
```

</Listing>

Gdy wywołujemy `fly` na instancji `Human`, kompilator domyślnie wywołuje metodę,
która jest bezpośrednio zaimplementowana na typie, jak pokazano w Listingu 20-18.

<Listing number="20-18" file-name="src/main.rs" caption="Wywołanie `fly` na instancji `Human`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-18/src/main.rs:here}}
```

</Listing>

Uruchomienie tego kodu wypisze `*waving arms furiously*`, pokazując, że Rust
wywołał metodę `fly` zaimplementowaną bezpośrednio na `Human`.

Aby wywołać metody `fly` z cechy `Pilot` lub cechy `Wizard`, musimy użyć
bardziej jawnej składni, aby określić, którą metodę `fly` mamy na myśli. Listing
20-19 demonstruje tę składnię.

<Listing number="20-19" file-name="src/main.rs" caption="Określanie, którą metodę `fly` cechy chcemy wywołać">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-19/src/main.rs:here}}
```

</Listing>

Określenie nazwy cechy przed nazwą metody wyjaśnia Rustowi, którą implementację
`fly` chcemy wywołać. Moglibyśmy również napisać `Human::fly(&person)`, co jest
równoważne `person.fly()`, którego użyliśmy w Listingu 20-19, ale jest to nieco
dłuższe do napisania, jeśli nie musimy rozróżniać.

Uruchomienie tego kodu wypisuje następujące:

```console
{{#include ../listings/ch20-advanced-features/listing-20-19/output.txt}}
```

Ponieważ metoda `fly` przyjmuje parametr `self`, gdybyśmy mieli dwa _typy_,
które obie implementują jedną _cechę_, Rust mógłby określić, której implementacji
cechy użyć na podstawie typu `self`.

Jednak funkcje powiązane, które nie są metodami, nie mają parametru `self`. Gdy
istnieje wiele typów lub cech, które definiują funkcje niebędące metodami o tej
samej nazwie funkcji, Rust nie zawsze wie, który typ masz na myśli, chyba że
użyjesz w pełni kwalifikowanej składni. Na przykład w Listingu 20-20 tworzymy
cechę dla schroniska dla zwierząt, które chce nazwać wszystkie szczenięta Spot.
Tworzymy cechę `Animal` z powiązaną funkcją niebędącą metodą `baby_name`. Cecha
`Animal` jest zaimplementowana dla struktury `Dog`, na której również
dostarczamy powiązaną funkcję niebędącą metodą `baby_name` bezpośrednio.

<Listing number="20-20" file-name="src/main.rs" caption="Cecha z funkcją powiązaną i typ z funkcją powiązaną o tej samej nazwie, który również implementuje cechę">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-20/src/main.rs}}
```

</Listing>

Implementujemy kod do nazywania wszystkich szczeniąt Spot w funkcji powiązanej
`baby_name`, która jest zdefiniowana na `Dog`. Typ `Dog` również implementuje
cechę `Animal`, która opisuje cechy, które mają wszystkie zwierzęta. Małe psy
nazywane są szczeniętami, i to jest wyrażone w implementacji cechy `Animal` na
`Dog` w funkcji `baby_name` powiązanej z cechą `Animal`.

W `main` wywołujemy funkcję `Dog::baby_name`, która wywołuje funkcję powiązaną
zdefiniowaną bezpośrednio na `Dog`. Ten kod wypisuje następujące:

```console
{{#include ../listings/ch20-advanced-features/listing-20-20/output.txt}}
```

To wyjście nie jest tym, czego chcieliśmy. Chcemy wywołać funkcję `baby_name`,
która jest częścią cechy `Animal`, którą zaimplementowaliśmy na `Dog`, aby kod
wypisał `A baby dog is called a puppy`. Technika określania nazwy cechy, której
użyliśmy w Listingu 20-19, nie pomaga tutaj; jeśli zmienimy `main` na kod w
Listingu 20-21, otrzymamy błąd kompilacji.

<Listing number="20-21" file-name="src/main.rs" caption="Próba wywołania funkcji `baby_name` z cechy `Animal`, ale Rust nie wie, której implementacji użyć">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-21/src/main.rs:here}}
```

</Listing>

Ponieważ `Animal::baby_name` nie ma parametru `self` i mogą być inne typy, które
implementują cechę `Animal`, Rust nie może określić, której implementacji
`Animal::baby_name` chcemy. Otrzymamy ten błąd kompilatora:

```console
{{#include ../listings/ch20-advanced-features/listing-20-21/output.txt}}
```

Aby rozróżnić i powiedzieć Rustowi, że chcemy użyć implementacji `Animal` dla
`Dog`, a nie implementacji `Animal` dla jakiegoś innego typu, musimy użyć w
pełni kwalifikowanej składni. Listing 20-22 demonstruje, jak użyć w pełni
kwalifikowanej składni.

<Listing number="20-22" file-name="src/main.rs" caption="Użycie w pełni kwalifikowanej składni, aby określić, że chcemy wywołać funkcję `baby_name` z cechy `Animal` zaimplementowanej na `Dog`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-22/src/main.rs:here}}
```

</Listing>

Dostarczamy Rustowi adnotację typu w nawiasach kątowych, która wskazuje, że
chcemy wywołać metodę `baby_name` z cechy `Animal` zaimplementowanej na `Dog`,
mówiąc, że chcemy traktować typ `Dog` jako `Animal` dla tego wywołania funkcji.
Ten kod teraz wypisze to, czego chcemy:

```console
{{#include ../listings/ch20-advanced-features/listing-20-22/output.txt}}
```

Ogólnie w pełni kwalifikowana składnia jest zdefiniowana następująco:

```rust,ignore
<Type as Trait>::function(receiver_if_method, next_arg, ...);
```

Dla funkcji powiązanych, które nie są metodami, nie byłoby `receiver`: byłaby
tylko lista innych argumentów. Możesz użyć w pełni kwalifikowanej składni
wszędzie tam, gdzie wywołujesz funkcje lub metody. Jednak możesz pominąć
dowolną część tej składni, którą Rust może określić z innych informacji w
programie. Musisz użyć tej bardziej rozwlekłej składni tylko w przypadkach, gdy
istnieje wiele implementacji, które używają tej samej nazwy, a Rust potrzebuje
pomocy, aby zidentyfikować, którą implementację chcesz wywołać.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-supertraits-to-require-one-traits-functionality-within-another-trait"></a>

### Użycie Supercech

Czasami możesz napisać definicję cechy, która zależy od innej cechy: aby typ
zaimplementował pierwszą cechę, chcesz wymagać, aby ten typ również
zaimplementował drugą cechę. Zrobiłbyś to tak, aby twoja definicja cechy mogła
wykorzystać powiązane elementy drugiej cechy. Cecha, na której opiera się twoja
definicja cechy, nazywana jest _supercechą_ twojej cechy.

Na przykład powiedzmy, że chcemy stworzyć cechę `OutlinePrint` z metodą
`outline_print`, która wypisze daną wartość sformatowaną tak, aby była
obramowana gwiazdkami. To znaczy, mając strukturę `Point`, która implementuje
cechę biblioteki standardowej `Display`, aby wynikiem było `(x, y)`, gdy
wywołamy `outline_print` na instancji `Point`, która ma `1` dla `x` i `3` dla
`y`, powinno wypisać następujące:

```text
**********
*        *
* (1, 3) *
*        *
**********
```

W implementacji metody `outline_print` chcemy użyć funkcjonalności cechy
`Display`. Dlatego musimy określić, że cecha `OutlinePrint` będzie działać tylko
dla typów, które również implementują `Display` i zapewniają funkcjonalność,
której potrzebuje `OutlinePrint`. Możemy to zrobić w definicji cechy, określając
`OutlinePrint: Display`. Ta technika jest podobna do dodawania ograniczenia
cechy do cechy. Listing 20-23 pokazuje implementację cechy `OutlinePrint`.

<Listing number="20-23" file-name="src/main.rs" caption="Implementacja cechy `OutlinePrint`, która wymaga funkcjonalności z `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-23/src/main.rs:here}}
```

</Listing>

Ponieważ określiliśmy, że `OutlinePrint` wymaga cechy `Display`, możemy użyć
funkcji `to_string`, która jest automatycznie zaimplementowana dla każdego typu,
który implementuje `Display`. Gdybyśmy spróbowali użyć `to_string` bez dodawania
dwukropka i określenia cechy `Display` po nazwie cechy, otrzymalibyśmy błąd
mówiący, że nie znaleziono metody o nazwie `to_string` dla typu `&Self` w
bieżącym zakresie.

Zobaczmy, co się dzieje, gdy próbujemy zaimplementować `OutlinePrint` na typie,
który nie implementuje `Display`, takim jak struktura `Point`:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/src/main.rs:here}}
```

</Listing>

Otrzymujemy błąd mówiący, że `Display` jest wymagane, ale nie zaimplementowane:

```console
{{#include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/output.txt}}
```

Aby to naprawić, implementujemy `Display` na `Point` i spełniamy ograniczenie,
którego wymaga `OutlinePrint`, w ten sposób:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-03-impl-display-for-point/src/main.rs:here}}
```

</Listing>

Następnie implementacja cechy `OutlinePrint` na `Point` skompiluje się pomyślnie
i możemy wywołać `outline_print` na instancji `Point`, aby wyświetlić ją w
obramowaniu gwiazdek.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-to-implement-external-traits-on-external-types"></a>
<a id="using-the-newtype-pattern-to-implement-external-traits"></a>

### Implementacja Zewnętrznych Cech za Pomocą Wzorca Newtype

W sekcji ["Implementacja Cechy na Typie"][implementing-a-trait-on-a-type]<!--
ignore --> w Rozdziale 10 wspomnieliśmy o regule sieroty, która stwierdza, że
możemy zaimplementować cechę na typie tylko wtedy, gdy cecha lub typ, lub oba,
są lokalne dla naszej skrzyni. Możliwe jest obejście tego ograniczenia za pomocą
wzorca newtype, który polega na utworzeniu nowego typu w strukturze krotkowej.
(Omówiliśmy struktury krotkowe w sekcji ["Tworzenie Różnych Typów za Pomocą
Struktur Krotkowych"][tuple-structs]<!-- ignore --> w Rozdziale 5.) Struktura
krotkowa będzie miała jedno pole i będzie cienkim opakowaniem wokół typu, dla
którego chcemy zaimplementować cechę. Następnie typ opakowania jest lokalny dla
naszej skrzyni i możemy zaimplementować cechę na opakowaniu. _Newtype_ to termin,
który pochodzi z języka programowania Haskell. Nie ma kary wydajności w czasie
wykonania za użycie tego wzorca, a typ opakowania jest elidowany w czasie
kompilacji.

Jako przykład powiedzmy, że chcemy zaimplementować `Display` na `Vec<T>`, czemu
reguła sieroty zapobiega nam robić bezpośrednio, ponieważ cecha `Display` i typ
`Vec<T>` są zdefiniowane poza naszą skrzynią. Możemy stworzyć strukturę
`Wrapper`, która przechowuje instancję `Vec<T>`; następnie możemy zaimplementować
`Display` na `Wrapper` i użyć wartości `Vec<T>`, jak pokazano w Listingu 20-24.

<Listing number="20-24" file-name="src/main.rs" caption="Tworzenie typu `Wrapper` wokół `Vec<String>`, aby zaimplementować `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-24/src/main.rs}}
```

</Listing>

Implementacja `Display` używa `self.0`, aby uzyskać dostęp do wewnętrznego
`Vec<T>`, ponieważ `Wrapper` jest strukturą krotkową, a `Vec<T>` jest elementem
pod indeksem 0 w krotce. Następnie możemy użyć funkcjonalności cechy `Display`
na `Wrapper`.

Wadą użycia tej techniki jest to, że `Wrapper` jest nowym typem, więc nie ma
metod wartości, którą przechowuje. Musielibyśmy zaimplementować wszystkie metody
`Vec<T>` bezpośrednio na `Wrapper` tak, aby metody delegowały do `self.0`, co
pozwoliłoby nam traktować `Wrapper` dokładnie jak `Vec<T>`. Gdybyśmy chcieli,
aby nowy typ miał każdą metodę, którą ma typ wewnętrzny, zaimplementowanie cechy
`Deref` na `Wrapper`, aby zwracała typ wewnętrzny, byłoby rozwiązaniem
(omówiliśmy implementację cechy `Deref` w sekcji ["Traktowanie Inteligentnych
Wskaźników Jak Zwykłych Referencji"][smart-pointer-deref]<!-- ignore --> w
Rozdziale 15). Gdybyśmy nie chcieli, aby typ `Wrapper` miał wszystkie metody
typu wewnętrznego — na przykład, aby ograniczyć zachowanie typu `Wrapper` —
musielibyśmy zaimplementować tylko te metody, które chcemy, ręcznie.

Ten wzorzec newtype jest również przydatny, nawet gdy cechy nie są zaangażowane.
Zmieńmy fokus i przyjrzyjmy się niektórym zaawansowanym sposobom interakcji z
systemem typów Rusta.

[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
[implementing-a-trait-on-a-type]: ch10-02-traits.html#implementing-a-trait-on-a-type
[traits]: ch10-02-traits.html
[smart-pointer-deref]: ch15-02-deref.html#treating-smart-pointers-like-regular-references
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
