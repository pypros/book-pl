<!-- Old headings. Do not remove or links may break. -->

<a id="traits-defining-shared-behavior"></a>

## Definiowanie wspólnego zachowania za pomocą cech

_Cecha_ definiuje funkcjonalność, którą ma określony typ i którą może dzielić z
innymi typami. Możemy używać cech do definiowania wspólnego zachowania w sposób abstrakcyjny.
Możemy używać _ograniczeń cech_, aby określić, że typ generyczny może być dowolnym typem, który ma
określone zachowanie.

> Uwaga: Cechy są podobne do funkcji często nazywanej _interfejsami_ w innych
> językach, chociaż z pewnymi różnicami.

### Definiowanie cechy

Zachowanie typu składa się z metod, które możemy wywołać na tym typie. Różne
typy dzielą to samo zachowanie, jeśli możemy wywołać te same metody na wszystkich tych
typach. Definicje cech to sposób na grupowanie sygnatur metod razem, aby
zdefiniować zestaw zachowań niezbędnych do osiągnięcia pewnego celu.

Na przykład, powiedzmy, że mamy wiele struktur, które przechowują różne rodzaje i
ilości tekstu: strukturę `NewsArticle`, która przechowuje wiadomość złożoną w
określonej lokalizacji, i `SocialPost`, który może mieć maksymalnie 280 znaków
wraz z metadanymi wskazującymi, czy był to nowy post, repost, czy
odpowiedź na inny post.

Chcemy stworzyć crate biblioteki agregatora mediów o nazwie `aggregator`, który może
wyświetlać podsumowania danych, które mogą być przechowywane w instancji `NewsArticle` lub
`SocialPost`. Aby to zrobić, potrzebujemy podsumowania z każdego typu i będziemy
żądać tego podsumowania przez wywołanie metody `summarize` na instancji. Listing
10-12 pokazuje definicję publicznej cechy `Summary`, która wyraża to
zachowanie.

<Listing number="10-12" file-name="src/lib.rs" caption="Cecha `Summary`, która składa się z zachowania dostarczonego przez metodę `summarize`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-12/src/lib.rs}}
```

</Listing>

Tutaj deklarujemy cechę używając słowa kluczowego `trait`, a następnie nazwy cechy,
którą w tym przypadku jest `Summary`. Deklarujemy również cechę jako `pub`, aby
crate'y zależne od tego crate'a mogły również korzystać z tej cechy, jak zobaczymy w
kilku przykładach. Wewnątrz nawiasów klamrowych deklarujemy sygnatury metod,
które opisują zachowania typów implementujących tę cechę, którą w
tym przypadku jest `fn summarize(&self) -> String`.

Po sygnaturze metody, zamiast dostarczać implementację w nawiasach
klamrowych, używamy średnika. Każdy typ implementujący tę cechę musi dostarczyć
własne niestandardowe zachowanie dla ciała metody. Kompilator wymusi,
że każdy typ, który ma cechę `Summary`, będzie miał metodę `summarize`
zdefiniowaną dokładnie z tą sygnaturą.

Cecha może mieć wiele metod w swoim ciele: Sygnatury metod są wymienione
jedna na linię, a każda linia kończy się średnikiem.

### Implementowanie cechy na typie

Teraz, gdy zdefiniowaliśmy pożądane sygnatury metod cechy `Summary`,
możemy zaimplementować ją na typach w naszym agregatorze mediów. Listing 10-13 pokazuje
implementację cechy `Summary` na strukturze `NewsArticle`, która używa
nagłówka, autora i lokalizacji do utworzenia wartości zwracanej przez
`summarize`. Dla struktury `SocialPost` definiujemy `summarize` jako nazwę użytkownika,
po której następuje cały tekst posta, zakładając, że zawartość posta jest
już ograniczona do 280 znaków.

<Listing number="10-13" file-name="src/lib.rs" caption="Implementacja cechy `Summary` na typach `NewsArticle` i `SocialPost`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-13/src/lib.rs:here}}
```

</Listing>

Implementowanie cechy na typie jest podobne do implementowania zwykłych metod.
Różnica polega na tym, że po `impl` umieszczamy nazwę cechy, którą chcemy zaimplementować,
następnie używamy słowa kluczowego `for`, a następnie określamy nazwę typu, dla którego chcemy
zaimplementować cechę. W bloku `impl` umieszczamy sygnatury metod,
które definicja cechy zdefiniowała. Zamiast dodawać średnik po każdej
sygnaturze, używamy nawiasów klamrowych i wypełniamy ciało metody konkretnym
zachowaniem, które chcemy, aby metody cechy miały dla określonego typu.

Teraz, gdy biblioteka zaimplementowała cechę `Summary` na `NewsArticle` i
`SocialPost`, użytkownicy crate'a mogą wywoływać metody cechy na instancjach
`NewsArticle` i `SocialPost` w taki sam sposób, w jaki wywołujemy zwykłe metody. Jedyna
różnica polega na tym, że użytkownik musi wprowadzić cechę do zakresu, a także
typy. Oto przykład, jak binarny crate mógłby użyć naszego crate'a biblioteki `aggregator`:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-01-calling-trait-method/src/main.rs}}
```

Ten kod wypisuje `1 new post: horse_ebooks: of course, as you probably already
know, people`.

Inne crate'y, które zależą od crate'a `aggregator`, mogą również wprowadzić cechę `Summary`
do zakresu, aby zaimplementować `Summary` na swoich własnych typach. Jedno ograniczenie, które należy
zauważyć, to że możemy zaimplementować cechę na typie tylko wtedy, gdy cecha lub
typ, lub oba, są lokalne dla naszego crate'a. Na przykład możemy zaimplementować cechy biblioteki
standardowej, takie jak `Display`, na niestandardowym typie, takim jak `SocialPost`, jako część
funkcjonalności naszego crate'a `aggregator`, ponieważ typ `SocialPost` jest lokalny dla naszego
crate'a `aggregator`. Możemy również zaimplementować `Summary` na `Vec<T>` w naszym
crate'ie `aggregator`, ponieważ cecha `Summary` jest lokalna dla naszego crate'a
`aggregator`.

Ale nie możemy implementować zewnętrznych cech na zewnętrznych typach. Na przykład nie możemy
zaimplementować cechy `Display` na `Vec<T>` w naszym crate'ie `aggregator`,
ponieważ `Display` i `Vec<T>` są zdefiniowane w bibliotece standardowej i
nie są lokalne dla naszego crate'a `aggregator`. To ograniczenie jest częścią właściwości
zwanej _spójnością_, a dokładniej _regułą sieroty_, tak nazwanej, ponieważ
typ rodzica nie jest obecny. Ta reguła zapewnia, że kod innych osób
nie może zepsuć twojego kodu i odwrotnie. Bez tej reguły dwa crate'y mogłyby
zaimplementować tę samą cechę dla tego samego typu, a Rust nie wiedziałby, której
implementacji użyć.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-implementations"></a>

### Używanie domyślnych implementacji

Czasami przydatne jest posiadanie domyślnego zachowania dla niektórych lub wszystkich metod
w cesze zamiast wymagania implementacji dla wszystkich metod na każdym typie.
Następnie, gdy implementujemy cechę na określonym typie, możemy zachować lub nadpisać
domyślne zachowanie każdej metody.

W Listingu 10-14 określamy domyślny ciąg dla metody `summarize` cechy
`Summary` zamiast tylko definiować sygnaturę metody, jak zrobiliśmy w
Listingu 10-12.

<Listing number="10-14" file-name="src/lib.rs" caption="Definiowanie cechy `Summary` z domyślną implementacją metody `summarize`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-14/src/lib.rs:here}}
```

</Listing>

Aby użyć domyślnej implementacji do podsumowania instancji `NewsArticle`, określamy
pusty blok `impl` z `impl Summary for NewsArticle {}`.

Mimo że nie definiujemy już metody `summarize` na `NewsArticle`
bezpośrednio, dostarczyliśmy domyślną implementację i określiliśmy, że
`NewsArticle` implementuje cechę `Summary`. W rezultacie nadal możemy wywołać
metodę `summarize` na instancji `NewsArticle`, w ten sposób:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-02-calling-default-impl/src/main.rs:here}}
```

Ten kod wypisuje `New article available! (Read more...)`.

Utworzenie domyślnej implementacji nie wymaga od nas zmiany czegokolwiek w
implementacji `Summary` na `SocialPost` w Listingu 10-13. Powodem jest
to, że składnia nadpisywania domyślnej implementacji jest taka sama jak
składnia implementowania metody cechy, która nie ma domyślnej
implementacji.

Domyślne implementacje mogą wywoływać inne metody w tej samej cesze, nawet jeśli te
inne metody nie mają domyślnej implementacji. W ten sposób cecha może
dostarczyć dużo użytecznej funkcjonalności i wymagać od implementatorów określenia tylko
małej jej części. Na przykład moglibyśmy zdefiniować cechę `Summary`, aby miała
metodę `summarize_author`, której implementacja jest wymagana, a następnie zdefiniować
metodę `summarize`, która ma domyślną implementację wywołującą metodę
`summarize_author`:

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:here}}
```

Aby użyć tej wersji `Summary`, musimy tylko zdefiniować `summarize_author`,
gdy implementujemy cechę na typie:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:impl}}
```

Po zdefiniowaniu `summarize_author` możemy wywołać `summarize` na instancjach
struktury `SocialPost`, a domyślna implementacja `summarize` wywoła
definicję `summarize_author`, którą dostarczyliśmy. Ponieważ zaimplementowaliśmy
`summarize_author`, cecha `Summary` dała nam zachowanie metody
`summarize` bez wymagania od nas napisania więcej kodu. Oto jak
to wygląda:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/main.rs:here}}
```

Ten kod wypisuje `1 new post: (Read more from @horse_ebooks...)`.

Zauważ, że nie jest możliwe wywołanie domyślnej implementacji z
nadpisującej implementacji tej samej metody.

<!-- Old headings. Do not remove or links may break. -->

<a id="traits-as-parameters"></a>

### Używanie cech jako parametrów

Teraz, gdy wiesz, jak definiować i implementować cechy, możemy zbadać, jak używać
cech do definiowania funkcji, które akceptują wiele różnych typów. Użyjemy cechy
`Summary`, którą zaimplementowaliśmy na typach `NewsArticle` i `SocialPost` w
Listingu 10-13, aby zdefiniować funkcję `notify`, która wywołuje metodę `summarize`
na swoim parametrze `item`, który jest pewnego typu implementującego cechę `Summary`.
Aby to zrobić, używamy składni `impl Trait`, w ten sposób:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-04-traits-as-parameters/src/lib.rs:here}}
```

Zamiast konkretnego typu dla parametru `item`, określamy słowo kluczowe `impl`
i nazwę cechy. Ten parametr akceptuje dowolny typ, który implementuje
określoną cechę. W ciele `notify` możemy wywołać dowolne metody na `item`,
które pochodzą z cechy `Summary`, takie jak `summarize`. Możemy wywołać `notify`
i przekazać dowolną instancję `NewsArticle` lub `SocialPost`. Kod, który wywołuje
funkcję z dowolnym innym typem, takim jak `String` lub `i32`, nie skompiluje się,
ponieważ te typy nie implementują `Summary`.

<!-- Old headings. Do not remove or links may break. -->

<a id="fixing-the-largest-function-with-trait-bounds"></a>

#### Składnia ograniczeń cech

Składnia `impl Trait` działa w prostych przypadkach, ale w rzeczywistości jest cukrem
składniowym dla dłuższej formy znanej jako _ograniczenie cechy_; wygląda to tak:

```rust,ignore
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
```

Ta dłuższa forma jest równoważna przykładowi z poprzedniej sekcji, ale jest
bardziej rozwlekła. Umieszczamy ograniczenia cech z deklaracją generycznego parametru
typu po dwukropku i wewnątrz nawiasów kątowych.

Składnia `impl Trait` jest wygodna i sprawia, że kod jest bardziej zwięzły w prostych
przypadkach, podczas gdy pełniejsza składnia ograniczeń cech może wyrażać większą złożoność w innych
przypadkach. Na przykład możemy mieć dwa parametry, które implementują `Summary`. Zrobienie
tego ze składnią `impl Trait` wygląda tak:

```rust,ignore
pub fn notify(item1: &impl Summary, item2: &impl Summary) {
```

Używanie `impl Trait` jest odpowiednie, jeśli chcemy, aby ta funkcja pozwalała `item1` i
`item2` mieć różne typy (o ile oba typy implementują `Summary`). Jeśli
chcemy wymusić, aby oba parametry miały ten sam typ, musimy użyć
ograniczenia cechy, w ten sposób:

```rust,ignore
pub fn notify<T: Summary>(item1: &T, item2: &T) {
```

Typ generyczny `T` określony jako typ parametrów `item1` i `item2`
ogranicza funkcję tak, że konkretny typ wartości
przekazanej jako argument dla `item1` i `item2` musi być taki sam.

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-multiple-trait-bounds-with-the--syntax"></a>

#### Wiele ograniczeń cech ze składnią `+`

Możemy również określić więcej niż jedno ograniczenie cechy. Powiedzmy, że chcieliśmy, aby `notify` używał
formatowania wyświetlania, a także `summarize` na `item`: Określamy w definicji `notify`,
że `item` musi implementować zarówno `Display`, jak i `Summary`. Możemy to zrobić
używając składni `+`:

```rust,ignore
pub fn notify(item: &(impl Summary + Display)) {
```

Składnia `+` jest również poprawna z ograniczeniami cech na typach generycznych:

```rust,ignore
pub fn notify<T: Summary + Display>(item: &T) {
```

Z dwoma określonymi ograniczeniami cech ciało `notify` może wywołać `summarize`
i użyć `{}` do sformatowania `item`.

#### Jaśniejsze ograniczenia cech z klauzulami `where`

Używanie zbyt wielu ograniczeń cech ma swoje wady. Każdy generyk ma własne
ograniczenia cech, więc funkcje z wieloma generycznymi parametrami typu mogą zawierać dużo
informacji o ograniczeniach cech między nazwą funkcji a jej listą parametrów,
sprawiając, że sygnatura funkcji jest trudna do odczytania. Z tego powodu Rust ma alternatywną
składnię do określania ograniczeń cech wewnątrz klauzuli `where` po sygnaturze
funkcji. Więc zamiast pisać to:

```rust,ignore
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {
```

możemy użyć klauzuli `where`, w ten sposób:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-07-where-clause/src/lib.rs:here}}
```

Sygnatura tej funkcji jest mniej zagracona: Nazwa funkcji, lista parametrów
i typ zwracany są blisko siebie, podobnie jak funkcja bez wielu
ograniczeń cech.

### Zwracanie typów implementujących cechy

Możemy również użyć składni `impl Trait` w pozycji zwracanej, aby zwrócić
wartość pewnego typu, który implementuje cechę, jak pokazano tutaj:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-05-returning-impl-trait/src/lib.rs:here}}
```

Używając `impl Summary` jako typu zwracanego, określamy, że funkcja
`returns_summarizable` zwraca pewien typ, który implementuje cechę `Summary`
bez nazywania konkretnego typu. W tym przypadku `returns_summarizable`
zwraca `SocialPost`, ale kod wywołujący tę funkcję nie musi tego wiedzieć.

Możliwość określenia typu zwracanego tylko przez cechę, którą implementuje, jest
szczególnie przydatna w kontekście domknięć i iteratorów, które omówimy w
Rozdziale 13. Domknięcia i iteratory tworzą typy, które zna tylko kompilator, lub
typy, które są bardzo długie do określenia. Składnia `impl Trait` pozwala zwięźle
określić, że funkcja zwraca pewien typ, który implementuje cechę `Iterator`
bez potrzeby wypisywania bardzo długiego typu.

Jednak możesz użyć `impl Trait` tylko wtedy, gdy zwracasz pojedynczy typ. Na
przykład ten kod, który zwraca albo `NewsArticle`, albo `SocialPost` z
typem zwracanym określonym jako `impl Summary`, nie zadziała:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-06-impl-trait-returns-one-type/src/lib.rs:here}}
```

Zwracanie albo `NewsArticle`, albo `SocialPost` nie jest dozwolone z powodu
ograniczeń dotyczących tego, jak składnia `impl Trait` jest zaimplementowana w kompilatorze.
Omówimy, jak napisać funkcję z tym zachowaniem w sekcji ["Używanie obiektów
cech do abstrakcji nad wspólnym zachowaniem"][trait-objects]<!-- ignore -->
Rozdziału 18.

### Używanie ograniczeń cech do warunkowego implementowania metod

Używając ograniczenia cechy z blokiem `impl`, który używa generycznych parametrów typu,
możemy implementować metody warunkowo dla typów, które implementują określone
cechy. Na przykład typ `Pair<T>` w Listingu 10-15 zawsze implementuje
funkcję `new`, aby zwrócić nową instancję `Pair<T>` (przypomnij sobie z sekcji ["Składnia
metod"][methods]<!-- ignore --> Rozdziału 5, że `Self` jest aliasem typu
dla typu bloku `impl`, którym w tym przypadku jest `Pair<T>`). Ale
w następnym bloku `impl` `Pair<T>` implementuje metodę `cmp_display` tylko wtedy, gdy
jego wewnętrzny typ `T` implementuje cechę `PartialOrd`, która umożliwia porównanie,
_i_ cechę `Display`, która umożliwia drukowanie.

<Listing number="10-15" file-name="src/lib.rs" caption="Warunkowe implementowanie metod na typie generycznym w zależności od ograniczeń cech">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-15/src/lib.rs}}
```

</Listing>

Możemy również warunkowo zaimplementować cechę dla dowolnego typu, który implementuje
inną cechę. Implementacje cechy na dowolnym typie, który spełnia
ograniczenia cech, nazywane są _implementacjami ogólnymi_ i są szeroko używane w
bibliotece standardowej Rusta. Na przykład biblioteka standardowa implementuje
cechę `ToString` na dowolnym typie, który implementuje cechę `Display`. Blok `impl`
w bibliotece standardowej wygląda podobnie do tego kodu:

```rust,ignore
impl<T: Display> ToString for T {
    // --snip--
}
```

Ponieważ biblioteka standardowa ma tę implementację ogólną, możemy wywołać
metodę `to_string` zdefiniowaną przez cechę `ToString` na dowolnym typie, który implementuje
cechę `Display`. Na przykład możemy zamienić liczby całkowite na odpowiadające im
wartości `String` w ten sposób, ponieważ liczby całkowite implementują `Display`:

```rust
let s = 3.to_string();
```

Implementacje ogólne pojawiają się w dokumentacji cechy w
sekcji "Implementors".

Cechy i ograniczenia cech pozwalają nam pisać kod, który używa generycznych parametrów typu, aby
zmniejszyć duplikację, ale również określić kompilatorowi, że chcemy, aby typ generyczny
miał określone zachowanie. Kompilator może następnie użyć informacji o ograniczeniach cech,
aby sprawdzić, czy wszystkie konkretne typy używane z naszym kodem zapewniają
poprawne zachowanie. W językach dynamicznie typowanych otrzymalibyśmy błąd w
czasie wykonania, gdybyśmy wywołali metodę na typie, który nie definiował metody. Ale Rust
przenosi te błędy do czasu kompilacji, więc jesteśmy zmuszeni naprawić problemy,
zanim nasz kod w ogóle będzie mógł działać. Dodatkowo nie musimy pisać kodu,
który sprawdza zachowanie w czasie wykonania, ponieważ już sprawdziliśmy w czasie
kompilacji. Czyniąc to, poprawiamy wydajność bez konieczności rezygnacji z elastyczności
generyków.

[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[methods]: ch05-03-method-syntax.html#method-syntax

