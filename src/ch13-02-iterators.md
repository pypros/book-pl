## Przetwarzanie serii elementów za pomocą iteratorów

Wzorzec iteratora pozwala wykonać pewne zadanie na sekwencji elementów po
kolei. Iterator jest odpowiedzialny za logikę iterowania po każdym elemencie i
określanie, kiedy sekwencja się zakończyła. Gdy używasz iteratorów, nie
musisz ponownie implementować tej logiki samodzielnie.

W Rust iteratory są _leniwe_, co oznacza, że nie mają efektu, dopóki nie wywołasz
metod, które konsumują iterator, aby go wykorzystać. Na przykład kod w
Listingu 13-10 tworzy iterator po elementach w wektorze `v1` przez wywołanie
metody `iter` zdefiniowanej na `Vec<T>`. Ten kod sam w sobie nie robi niczego
użytecznego.

<Listing number="13-10" file-name="src/main.rs" caption="Tworzenie iteratora">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-10/src/main.rs:here}}
```

</Listing>

Iterator jest przechowywany w zmiennej `v1_iter`. Gdy już utworzyliśmy
iterator, możemy go użyć na wiele sposobów. W Listingu 3-5 iterowaliśmy po
tablicy używając pętli `for`, aby wykonać jakiś kod na każdym z jej elementów. Pod
maską to niejawnie utworzyło, a następnie skonsumowało iterator, ale pominęliśmy
dokładnie, jak to działa, do teraz.

W przykładzie w Listingu 13-11 oddzielamy utworzenie iteratora od
użycia iteratora w pętli `for`. Gdy pętla `for` jest wywoływana używając
iteratora w `v1_iter`, każdy element w iteratorze jest używany w jednej
iteracji pętli, która drukuje każdą wartość.

<Listing number="13-11" file-name="src/main.rs" caption="Używanie iteratora w pętli `for`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-11/src/main.rs:here}}
```

</Listing>

W językach, które nie mają iteratorów dostarczanych przez ich biblioteki standardowe,
prawdopodobnie napisałbyś tę samą funkcjonalność, zaczynając zmienną od indeksu
0, używając tej zmiennej do indeksowania wektora, aby uzyskać wartość, i
zwiększając wartość zmiennej w pętli, aż osiągnie całkowitą liczbę
elementów w wektorze.

Iteratory obsługują całą tę logikę za ciebie, zmniejszając powtarzalny kod, który
mógłbyś potencjalnie zepsuć. Iteratory dają ci większą elastyczność w używaniu tej samej
logiki z wieloma różnymi rodzajami sekwencji, nie tylko strukturami danych, które możesz
indeksować, jak wektory. Zbadajmy, jak iteratory to robią.

### Cecha `Iterator` i metoda `next`

Wszystkie iteratory implementują cechę o nazwie `Iterator`, która jest zdefiniowana w
bibliotece standardowej. Definicja cechy wygląda tak:

```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;

    // metody z domyślnymi implementacjami pominięte
}
```

Zauważ, że ta definicja używa nowej składni: `type Item` i `Self::Item`,
które definiują typ skojarzony z tą cechą. Porozmawiamy o
typach skojarzonych szczegółowo w Rozdziale 20. Na razie wszystko, co musisz wiedzieć, to że
ten kod mówi, że implementacja cechy `Iterator` wymaga również zdefiniowania
typu `Item`, i ten typ `Item` jest używany w typie zwracanym metody `next`.
Innymi słowy, typ `Item` będzie typem zwracanym z
iteratora.

Cecha `Iterator` wymaga od implementatorów zdefiniowania tylko jednej metody:
metody `next`, która zwraca jeden element iteratora na raz, opakowany w
`Some`, a gdy iteracja się kończy, zwraca `None`.

Możemy wywołać metodę `next` na iteratorach bezpośrednio; Listing 13-12 demonstruje,
jakie wartości są zwracane z powtarzających się wywołań `next` na iteratorze utworzonym
z wektora.

<Listing number="13-12" file-name="src/lib.rs" caption="Wywoływanie metody `next` na iteratorze">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-12/src/lib.rs:here}}
```

</Listing>

Zauważ, że musieliśmy uczynić `v1_iter` mutowalnym: Wywołanie metody `next` na
iteratorze zmienia stan wewnętrzny, którego iterator używa do śledzenia, gdzie
jest w sekwencji. Innymi słowy, ten kod _konsumuje_, czyli zużywa,
iterator. Każde wywołanie `next` zjada element z iteratora. Nie musieliśmy
uczynić `v1_iter` mutowalnym, gdy używaliśmy pętli `for`, ponieważ pętla przejęła
własność `v1_iter` i uczyniła go mutowalnym za kulisami.

Zauważ również, że wartości, które otrzymujemy z wywołań `next`, to niemutowalne
referencje do wartości w wektorze. Metoda `iter` produkuje iterator
po niemutowalnych referencjach. Jeśli chcemy utworzyć iterator, który przejmuje
własność `v1` i zwraca posiadane wartości, możemy wywołać `into_iter` zamiast
`iter`. Podobnie, jeśli chcemy iterować po mutowalnych referencjach, możemy wywołać
`iter_mut` zamiast `iter`.

### Metody, które konsumują iterator

Cecha `Iterator` ma wiele różnych metod z domyślnymi
implementacjami dostarczonymi przez bibliotekę standardową; możesz dowiedzieć się o tych
metodach, patrząc w dokumentację API biblioteki standardowej dla cechy `Iterator`.
Niektóre z tych metod wywołują metodę `next` w swojej definicji, co
jest powodem, dla którego musisz zaimplementować metodę `next` podczas implementacji
cechy `Iterator`.

Metody, które wywołują `next`, są nazywane _adapterami konsumującymi_, ponieważ ich wywołanie
zużywa iterator. Jednym przykładem jest metoda `sum`, która przejmuje własność
iteratora i iteruje przez elementy, wielokrotnie wywołując `next`, tym samym
konsumując iterator. W miarę iterowania dodaje każdy element do bieżącej
sumy i zwraca sumę, gdy iteracja jest zakończona. Listing 13-13 ma
test ilustrujący użycie metody `sum`.

<Listing number="13-13" file-name="src/lib.rs" caption="Wywoływanie metody `sum`, aby uzyskać sumę wszystkich elementów w iteratorze">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-13/src/lib.rs:here}}
```

</Listing>

Nie możemy użyć `v1_iter` po wywołaniu `sum`, ponieważ `sum` przejmuje
własność iteratora, na którym go wywołujemy.

### Metody, które produkują inne iteratory

_Adaptery iteratorów_ to metody zdefiniowane na cesze `Iterator`, które nie
konsumują iteratora. Zamiast tego produkują różne iteratory przez zmianę
jakiegoś aspektu oryginalnego iteratora.

Listing 13-14 pokazuje przykład wywołania metody adaptera iteratora `map`,
która przyjmuje domknięcie do wywołania na każdym elemencie, gdy elementy są iterowane.
Metoda `map` zwraca nowy iterator, który produkuje zmodyfikowane elementy.
Domknięcie tutaj tworzy nowy iterator, w którym każdy element z wektora będzie
zwiększony o 1.

<Listing number="13-14" file-name="src/main.rs" caption="Wywoływanie adaptera iteratora `map`, aby utworzyć nowy iterator">

```rust,not_desired_behavior
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-14/src/main.rs:here}}
```

</Listing>

Jednak ten kod produkuje ostrzeżenie:

```console
{{#include ../listings/ch13-functional-features/listing-13-14/output.txt}}
```

Kod w Listingu 13-14 nic nie robi; domknięcie, które określiliśmy,
nigdy nie jest wywoływane. Ostrzeżenie przypomina nam dlaczego: Adaptery iteratorów są leniwe, i
musimy skonsumować iterator tutaj.

Aby naprawić to ostrzeżenie i skonsumować iterator, użyjemy metody `collect`,
której użyliśmy z `env::args` w Listingu 12-1. Ta metoda konsumuje
iterator i zbiera wynikowe wartości do typu danych kolekcji.

W Listingu 13-15 zbieramy wyniki iterowania po iteratorze, który jest
zwracany z wywołania `map`, do wektora. Ten wektor będzie zawierał
każdy element z oryginalnego wektora, zwiększony o 1.

<Listing number="13-15" file-name="src/main.rs" caption="Wywoływanie metody `map`, aby utworzyć nowy iterator, a następnie wywoływanie metody `collect`, aby skonsumować nowy iterator i utworzyć wektor">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-15/src/main.rs:here}}
```

</Listing>

Ponieważ `map` przyjmuje domknięcie, możemy określić dowolną operację, którą chcemy wykonać
na każdym elemencie. To jest świetny przykład tego, jak domknięcia pozwalają dostosować pewne
zachowanie, jednocześnie ponownie używając zachowania iteracji, które zapewnia cecha `Iterator`.

Możesz łączyć wiele wywołań adapterów iteratorów, aby wykonać złożone akcje w
czytelny sposób. Ale ponieważ wszystkie iteratory są leniwe, musisz wywołać jedną z
metod adaptera konsumującego, aby uzyskać wyniki z wywołań adapterów iteratorów.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-closures-that-capture-their-environment"></a>

### Domknięcia, które przechwytują swoje środowisko

Wiele adapterów iteratorów przyjmuje domknięcia jako argumenty, i zazwyczaj domknięcia,
które określimy jako argumenty dla adapterów iteratorów, będą domknięciami, które przechwytują
swoje środowisko.

W tym przykładzie użyjemy metody `filter`, która przyjmuje domknięcie.
Domknięcie otrzymuje element z iteratora i zwraca `bool`. Jeśli domknięcie
zwraca `true`, wartość będzie uwzględniona w iteracji produkowanej przez
`filter`. Jeśli domknięcie zwraca `false`, wartość nie będzie uwzględniona.

W Listingu 13-16 używamy `filter` z domknięciem, które przechwytuje zmienną `shoe_size`
ze swojego środowiska, aby iterować po kolekcji instancji struktury `Shoe`.
Zwróci tylko buty, które mają określony rozmiar.

<Listing number="13-16" file-name="src/lib.rs" caption="Używanie metody `filter` z domknięciem, które przechwytuje `shoe_size`">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-16/src/lib.rs}}
```

</Listing>

Funkcja `shoes_in_size` przejmuje własność wektora butów i rozmiaru buta
jako parametry. Zwraca wektor zawierający tylko buty określonego
rozmiaru.

W ciele `shoes_in_size` wywołujemy `into_iter`, aby utworzyć iterator, który
przejmuje własność wektora. Następnie wywołujemy `filter`, aby zaadaptować ten iterator
do nowego iteratora, który zawiera tylko elementy, dla których domknięcie zwraca
`true`.

Domknięcie przechwytuje parametr `shoe_size` ze środowiska i
porównuje wartość z rozmiarem każdego buta, zachowując tylko buty o rozmiarze
określonym. Na koniec wywołanie `collect` zbiera wartości zwrócone przez
zaadaptowany iterator do wektora, który jest zwracany przez funkcję.

Test pokazuje, że gdy wywołujemy `shoes_in_size`, otrzymujemy z powrotem tylko buty, które
mają taki sam rozmiar jak wartość, którą określiliśmy.

