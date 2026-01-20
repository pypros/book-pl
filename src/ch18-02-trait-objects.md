<!-- Old headings. Do not remove or links may break. -->

<a id="using-trait-objects-that-allow-for-values-of-different-types"></a>

## Używanie obiektów cech do abstrakcji nad wspólnym zachowaniem

W Rozdziale 8 wspomnieliśmy, że jednym z ograniczeń wektorów jest to, że mogą
przechowywać elementy tylko jednego typu. Stworzyliśmy obejście w Listingu 8-9, gdzie
zdefiniowaliśmy enum `SpreadsheetCell`, który miał warianty do przechowywania liczb całkowitych, zmiennoprzecinkowych
i tekstu. To oznaczało, że mogliśmy przechowywać różne typy danych w każdej komórce i
nadal mieć wektor reprezentujący wiersz komórek. To jest całkowicie dobre
rozwiązanie, gdy nasze wymienne elementy są stałym zestawem typów, które znamy,
gdy nasz kod jest kompilowany.

Jednak czasami chcemy, aby użytkownik naszej biblioteki mógł rozszerzyć zestaw
typów, które są ważne w określonej sytuacji. Aby pokazać, jak moglibyśmy to osiągnąć,
stworzymy przykładowe narzędzie graficznego interfejsu użytkownika (GUI), które iteruje
przez listę elementów, wywołując metodę `draw` na każdym, aby narysować go na
ekranie—powszechna technika dla narzędzi GUI. Stworzymy skrzynię biblioteczną o nazwie
`gui`, która zawiera strukturę biblioteki GUI. Ta skrzynia może zawierać
niektóre typy do użycia przez ludzi, takie jak `Button` lub `TextField`. Ponadto
użytkownicy `gui` będą chcieli tworzyć własne typy, które mogą być rysowane: Na
przykład jeden programista może dodać `Image`, a inny może dodać
`SelectBox`.

W czasie pisania biblioteki nie możemy znać i zdefiniować wszystkich typów,
które inni programiści mogą chcieć stworzyć. Ale wiemy, że `gui` musi śledzić
wiele wartości różnych typów i musi wywołać metodę `draw`
na każdej z tych różnie typowanych wartości. Nie musi wiedzieć dokładnie, co
się stanie, gdy wywołamy metodę `draw`, tylko że wartość będzie miała tę
metodę dostępną do wywołania.

Aby to zrobić w języku z dziedziczeniem, moglibyśmy zdefiniować klasę o nazwie
`Component`, która ma metodę o nazwie `draw`. Inne klasy, takie jak
`Button`, `Image` i `SelectBox`, dziedziczyłyby z `Component` i tym samym
dziedziczyłyby metodę `draw`. Każda mogłaby nadpisać metodę `draw`, aby zdefiniować
swoje niestandardowe zachowanie, ale framework mógłby traktować wszystkie typy tak, jakby
były instancjami `Component` i wywoływać `draw` na nich. Ale ponieważ Rust
nie ma dziedziczenia, potrzebujemy innego sposobu strukturyzacji biblioteki `gui`, aby
pozwolić użytkownikom tworzyć nowe typy kompatybilne z biblioteką.

### Definiowanie cechy dla wspólnego zachowania

Aby zaimplementować zachowanie, które chcemy, aby `gui` miało, zdefiniujemy cechę
o nazwie `Draw`, która będzie miała jedną metodę o nazwie `draw`. Następnie możemy zdefiniować
wektor, który przyjmuje obiekt cechy. _Obiekt cechy_ wskazuje zarówno na instancję
typu implementującego naszą określoną cechę, jak i na tabelę używaną do wyszukiwania metod cechy
na tym typie w czasie wykonywania. Tworzymy obiekt cechy, określając jakiś
rodzaj wskaźnika, taki jak referencja lub inteligentny wskaźnik `Box<T>`, następnie
słowo kluczowe `dyn`, a następnie określając odpowiednią cechę. (Porozmawiamy o
powodzie, dla którego obiekty cech muszą używać wskaźnika w ["Typy o dynamicznym rozmiarze i
cecha `Sized`"][dynamically-sized]<!-- ignore --> w Rozdziale 20.) Możemy używać
obiektów cech zamiast typu generycznego lub konkretnego. Gdziekolwiek używamy obiektu
cechy, system typów Rusta zapewni w czasie kompilacji, że każda wartość używana w
tym kontekście zaimplementuje cechę obiektu cechy. W konsekwencji nie
musimy znać wszystkich możliwych typów w czasie kompilacji.

Wspomnieliśmy, że w Ruście powstrzymujemy się od nazywania struktur i enumów
"obiektami", aby odróżnić je od obiektów innych języków. W strukturze lub
enumie dane w polach struktury i zachowanie w blokach `impl` są
oddzielone, podczas gdy w innych językach dane i zachowanie połączone w jedną
koncepcję są często nazywane obiektem. Obiekty cech różnią się od obiektów w innych
językach tym, że nie możemy dodać danych do obiektu cechy. Obiekty cech nie są tak
ogólnie użyteczne jak obiekty w innych językach: Ich specyficznym celem jest
pozwolenie na abstrakcję nad wspólnym zachowaniem.

Listing 18-3 pokazuje, jak zdefiniować cechę o nazwie `Draw` z jedną metodą o nazwie
`draw`.

<Listing number="18-3" file-name="src/lib.rs" caption="Definicja cechy `Draw`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-03/src/lib.rs}}
```

</Listing>

Ta składnia powinna wyglądać znajomo z naszych dyskusji o tym, jak definiować cechy
w Rozdziale 10. Następnie pojawia się nowa składnia: Listing 18-4 definiuje strukturę o nazwie
`Screen`, która przechowuje wektor o nazwie `components`. Ten wektor jest typu
`Box<dyn Draw>`, który jest obiektem cechy; jest to zastępnik dla dowolnego typu wewnątrz
`Box`, który implementuje cechę `Draw`.

<Listing number="18-4" file-name="src/lib.rs" caption="Definicja struktury `Screen` z polem `components` przechowującym wektor obiektów cech, które implementują cechę `Draw`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-04/src/lib.rs:here}}
```

</Listing>

Na strukturze `Screen` zdefiniujemy metodę o nazwie `run`, która wywoła
metodę `draw` na każdym z jej `components`, jak pokazano w Listingu 18-5.

<Listing number="18-5" file-name="src/lib.rs" caption="Metoda `run` na `Screen`, która wywołuje metodę `draw` na każdym komponencie">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-05/src/lib.rs:here}}
```

</Listing>

To działa inaczej niż definiowanie struktury, która używa parametru typu generycznego
z ograniczeniami cech. Parametr typu generycznego może być podstawiony tylko
jednym konkretnym typem na raz, podczas gdy obiekty cech pozwalają na wiele
konkretnych typów do wypełnienia obiektu cechy w czasie wykonywania. Na przykład moglibyśmy
zdefiniować strukturę `Screen` używając typu generycznego i ograniczenia cechy,
jak w Listingu 18-6.

<Listing number="18-6" file-name="src/lib.rs" caption="Alternatywna implementacja struktury `Screen` i jej metody `run` używająca generyków i ograniczeń cech">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-06/src/lib.rs:here}}
```

</Listing>

To ogranicza nas do instancji `Screen`, która ma listę komponentów wszystkich
typu `Button` lub wszystkich typu `TextField`. Jeśli będziesz miał tylko kiedykolwiek jednorodne
kolekcje, używanie generyków i ograniczeń cech jest preferowane, ponieważ
definicje będą monomorfizowane w czasie kompilacji, aby używać konkretnych typów.

Z drugiej strony, z metodą używającą obiektów cech, jedna instancja `Screen`
może przechowywać `Vec<T>`, który zawiera `Box<Button>`, a także
`Box<TextField>`. Przyjrzyjmy się, jak to działa, a następnie porozmawiamy o
implikacjach wydajności w czasie wykonywania.

### Implementowanie cechy

Teraz dodamy niektóre typy, które implementują cechę `Draw`. Dostarczymy
typ `Button`. Ponownie, faktyczne implementowanie biblioteki GUI wykracza poza zakres
tej książki, więc metoda `draw` nie będzie miała żadnej użytecznej implementacji w swoim
ciele. Aby wyobrazić sobie, jak mogłaby wyglądać implementacja, struktura `Button`
może mieć pola dla `width`, `height` i `label`, jak pokazano w Listingu 18-7.

<Listing number="18-7" file-name="src/lib.rs" caption="Struktura `Button`, która implementuje cechę `Draw`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-07/src/lib.rs:here}}
```

</Listing>

Pola `width`, `height` i `label` na `Button` będą różnić się od
pól na innych komponentach; na przykład typ `TextField` może mieć te
same pola plus pole `placeholder`. Każdy z typów, które chcemy narysować na
ekranie, zaimplementuje cechę `Draw`, ale użyje innego kodu w
metodzie `draw`, aby zdefiniować, jak narysować ten konkretny typ, jak `Button` ma tutaj
(bez rzeczywistego kodu GUI, jak wspomniano). Typ `Button`, na przykład,
może mieć dodatkowy blok `impl` zawierający metody związane z tym, co
się dzieje, gdy użytkownik kliknie przycisk. Tego rodzaju metody nie będą miały zastosowania do
typów takich jak `TextField`.

Jeśli ktoś używający naszej biblioteki zdecyduje się zaimplementować strukturę `SelectBox`, która ma
pola `width`, `height` i `options`, zaimplementowałby również cechę `Draw`
na typie `SelectBox`, jak pokazano w Listingu 18-8.

<Listing number="18-8" file-name="src/main.rs" caption="Inna skrzynia używająca `gui` i implementująca cechę `Draw` na strukturze `SelectBox`">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-08/src/main.rs:here}}
```

</Listing>

Użytkownik naszej biblioteki może teraz napisać swoją funkcję `main`, aby utworzyć instancję `Screen`.
Do instancji `Screen` może dodać `SelectBox` i `Button`,
umieszczając każdy w `Box<T>`, aby stał się obiektem cechy. Może następnie wywołać
metodę `run` na instancji `Screen`, która wywoła `draw` na każdym z
komponentów. Listing 18-9 pokazuje tę implementację.

<Listing number="18-9" file-name="src/main.rs" caption="Używanie obiektów cech do przechowywania wartości różnych typów, które implementują tę samą cechę">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-09/src/main.rs:here}}
```

</Listing>

Gdy pisaliśmy bibliotekę, nie wiedzieliśmy, że ktoś może dodać typ
`SelectBox`, ale nasza implementacja `Screen` była w stanie operować na
nowym typie i narysować go, ponieważ `SelectBox` implementuje cechę `Draw`, co
oznacza, że implementuje metodę `draw`.

Ta koncepcja—bycia zainteresowanym tylko komunikatami, na które wartość odpowiada,
a nie konkretnym typem wartości—jest podobna do koncepcji _duck
typing_ w języka dynamicznie typowanych: Jeśli chodzi jak kaczka i kwacze jak
kaczka, to musi być kaczka! W implementacji `run` na `Screen` w
Listingu 18-5, `run` nie musi wiedzieć, jaki jest konkretny typ każdego
komponentu. Nie sprawdza, czy komponent jest instancją `Button`
czy `SelectBox`, po prostu wywołuje metodę `draw` na komponencie. Przez
określenie `Box<dyn Draw>` jako typu wartości w wektorze `components`
zdefiniowaliśmy `Screen`, aby potrzebował wartości, na których możemy wywołać metodę `draw`.

Zaletą używania obiektów cech i systemu typów Rusta do pisania kodu
podobnego do kodu używającego duck typing jest to, że nigdy nie musimy sprawdzać, czy
wartość implementuje określoną metodę w czasie wykonywania, ani martwić się o otrzymanie błędów,
jeśli wartość nie implementuje metody, ale i tak ją wywołujemy. Rust nie skompiluje
naszego kodu, jeśli wartości nie implementują cech, których potrzebują obiekty cech.

Na przykład Listing 18-10 pokazuje, co się dzieje, jeśli spróbujemy utworzyć `Screen`
z `String` jako komponentem.

<Listing number="18-10" file-name="src/main.rs" caption="Próba użycia typu, który nie implementuje cechy obiektu cechy">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-10/src/main.rs}}
```

</Listing>

Otrzymamy ten błąd, ponieważ `String` nie implementuje cechy `Draw`:

```console
{{#include ../listings/ch18-oop/listing-18-10/output.txt}}
```

Ten błąd daje nam znać, że albo przekazujemy coś do `Screen`, czego nie
zamierzaliśmy przekazać, i dlatego powinniśmy przekazać inny typ, albo powinniśmy zaimplementować
`Draw` na `String`, aby `Screen` mógł wywołać `draw` na nim.

<!-- Old headings. Do not remove or links may break. -->

<a id="trait-objects-perform-dynamic-dispatch"></a>

### Wykonywanie dynamicznego wysyłania

Przypomnij sobie w ["Wydajność kodu używającego
generyków"][performance-of-code-using-generics]<!-- ignore --> w Rozdziale 10 naszą
dyskusję o procesie monomorfizacji wykonywanym na generykach przez
kompilator: Kompilator generuje niegeneryczne implementacje funkcji i
metod dla każdego konkretnego typu, którego używamy zamiast parametru typu generycznego.
Kod, który wynika z monomorfizacji, wykonuje _statyczne
wysyłanie_, które ma miejsce, gdy kompilator wie, jaką metodę wywołujesz w
czasie kompilacji. Jest to przeciwieństwo _dynamicznego wysyłania_, które ma miejsce, gdy kompilator
nie może powiedzieć w czasie kompilacji, którą metodę wywołujesz. W przypadkach dynamicznego wysyłania
kompilator emituje kod, który w czasie wykonywania będzie wiedział, którą metodę wywołać.

Gdy używamy obiektów cech, Rust musi używać dynamicznego wysyłania. Kompilator nie
wie wszystkich typów, które mogą być używane z kodem używającym obiektów cech,
więc nie wie, którą metodę zaimplementowaną na którym typie wywołać. Zamiast tego, w
czasie wykonywania, Rust używa wskaźników wewnątrz obiektu cechy, aby wiedzieć, którą metodę
wywołać. To wyszukiwanie wiąże się z kosztem w czasie wykonywania, który nie występuje przy statycznym wysyłaniu.
Dynamiczne wysyłanie również uniemożliwia kompilatorowi wybór wstawiania kodu metody
inline, co z kolei uniemożliwia niektóre optymalizacje, a Rust ma pewne zasady dotyczące
tego, gdzie możesz, a gdzie nie możesz używać dynamicznego wysyłania, zwane _kompatybilnością dyn_. Te
zasady wykraczają poza zakres tej dyskusji, ale możesz przeczytać więcej o nich
[w referencji][dyn-compatibility]<!-- ignore -->. Jednak uzyskaliśmy dodatkową
elastyczność w kodzie, który napisaliśmy w Listingu 18-5 i byliśmy w stanie obsłużyć
w Listingu 18-9, więc jest to kompromis do rozważenia.

[performance-of-code-using-generics]: ch10-01-syntax.html#performance-of-code-using-generics
[dynamically-sized]: ch20-03-advanced-types.html#dynamically-sized-types-and-the-sized-trait
[dyn-compatibility]: https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility
