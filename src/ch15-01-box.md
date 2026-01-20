## Używanie `Box<T>` do wskazywania danych na stercie

Najprostszym inteligentnym wskaźnikiem jest box, którego typ jest zapisywany jako
`Box<T>`. _Boxy_ pozwalają przechowywać dane na stercie zamiast na stosie.
To, co pozostaje na stosie, to wskaźnik do danych na stercie. Odwołaj się do Rozdziału 4,
aby przypomnieć sobie różnicę między stosem a stertą.

Boxy nie mają narzutu wydajnościowego, poza przechowywaniem swoich danych na
stercie zamiast na stosie. Ale nie mają też wielu dodatkowych możliwości.
Będziesz ich używać najczęściej w tych sytuacjach:

- Gdy masz typ, którego rozmiar nie może być znany w czasie kompilacji, i chcesz
  użyć wartości tego typu w kontekście, który wymaga dokładnego rozmiaru
- Gdy masz dużą ilość danych i chcesz przenieść własność, ale
  zapewnić, że dane nie zostaną skopiowane, gdy to zrobisz
- Gdy chcesz posiadać wartość i zależy ci tylko na tym, że jest to typ, który
  implementuje określoną cechę, a nie jest konkretnym typem

Zademonstrujemy pierwszą sytuację w ["Umożliwianie typów rekurencyjnych za pomocą
boxów"](#enabling-recursive-types-with-boxes)<!-- ignore -->. W drugim
przypadku przenoszenie własności dużej ilości danych może zająć dużo czasu,
ponieważ dane są kopiowane na stosie. Aby poprawić wydajność w tej
sytuacji, możemy przechować dużą ilość danych na stercie w boxie. Wtedy
tylko niewielka ilość danych wskaźnika jest kopiowana na stosie, podczas gdy
dane, do których się odnosi, pozostają w jednym miejscu na stercie. Trzeci przypadek jest znany jako
_obiekt cechy_, a ["Używanie obiektów cech do abstrakcji nad wspólnym
zachowaniem"][trait-objects]<!-- ignore --> w Rozdziale 18 jest poświęcony temu
tematowi. Więc to, czego się tutaj nauczysz, zastosujesz ponownie w tej sekcji!

<!-- Old headings. Do not remove or links may break. -->

<a id="using-boxt-to-store-data-on-the-heap"></a>

### Przechowywanie danych na stercie

Zanim omówimy przypadek użycia przechowywania na stercie dla `Box<T>`, omówimy
składnię i sposób interakcji z wartościami przechowywanymi w `Box<T>`.

Listing 15-1 pokazuje, jak użyć boxa do przechowania wartości `i32` na stercie.

<Listing number="15-1" file-name="src/main.rs" caption="Przechowywanie wartości `i32` na stercie za pomocą boxa">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-01/src/main.rs}}
```

</Listing>

Definiujemy zmienną `b` tak, aby miała wartość `Box`, który wskazuje na
wartość `5`, która jest alokowana na stercie. Ten program wydrukuje `b = 5`; w
tym przypadku możemy uzyskać dostęp do danych w boxie podobnie jak byśmy to zrobili, gdyby te
dane były na stosie. Tak jak każda posiadana wartość, gdy box wychodzi poza
zakres, jak `b` robi na końcu `main`, zostanie zdealokowany.
Dealokacja następuje zarówno dla boxa (przechowywanego na stosie), jak i danych, na które
wskazuje (przechowywanych na stercie).

Umieszczanie pojedynczej wartości na stercie nie jest bardzo użyteczne, więc nie będziesz używać boxów
samodzielnie w ten sposób bardzo często. Posiadanie wartości takich jak pojedynczy `i32` na
stosie, gdzie są przechowywane domyślnie, jest bardziej odpowiednie w większości
sytuacji. Spójrzmy na przypadek, w którym boxy pozwalają nam definiować typy, których
nie moglibyśmy zdefiniować, gdybyśmy nie mieli boxów.

### Umożliwianie typów rekurencyjnych za pomocą boxów

Wartość _typu rekurencyjnego_ może mieć inną wartość tego samego typu jako część
siebie. Typy rekurencyjne stanowią problem, ponieważ Rust musi wiedzieć w czasie kompilacji,
ile miejsca zajmuje typ. Jednak zagnieżdżanie wartości typów rekurencyjnych
mogłoby teoretycznie trwać w nieskończoność, więc Rust nie może wiedzieć, ile miejsca
wartość potrzebuje. Ponieważ boxy mają znany rozmiar, możemy umożliwić typy rekurencyjne
przez wstawienie boxa w definicji typu rekurencyjnego.

Jako przykład typu rekurencyjnego zbadajmy listę cons. To jest typ danych
powszechnie spotykany w językach programowania funkcyjnego. Typ listy cons,
który zdefiniujemy, jest prosty z wyjątkiem rekurencji; dlatego
koncepcje w przykładzie, z którym będziemy pracować, będą przydatne za każdym razem, gdy wejdziesz w
bardziej złożone sytuacje obejmujące typy rekurencyjne.

<!-- Old headings. Do not remove or links may break. -->

<a id="more-information-about-the-cons-list"></a>

#### Zrozumienie listy cons

_Lista cons_ to struktura danych, która pochodzi z języka programowania Lisp
i jego dialektów, składa się z zagnieżdżonych par i jest wersją Lisp
listy połączonej. Jej nazwa pochodzi od funkcji `cons` (skrót od _construct
function_) w Lisp, która konstruuje nową parę z dwóch argumentów. Przez
wywoływanie `cons` na parze składającej się z wartości i innej pary możemy
konstruować listy cons składające się z rekurencyjnych par.

Na przykład, oto pseudokodowa reprezentacja listy cons zawierającej
listę `1, 2, 3` z każdą parą w nawiasach:

```text
(1, (2, (3, Nil)))
```

Każdy element na liście cons zawiera dwa elementy: wartość bieżącego elementu
i następnego elementu. Ostatni element na liście zawiera tylko wartość o nazwie
`Nil` bez następnego elementu. Lista cons jest produkowana przez rekurencyjne wywoływanie
funkcji `cons`. Kanoniczna nazwa oznaczająca przypadek bazowy rekurencji to
`Nil`. Zauważ, że to nie jest to samo co koncepcja "null" lub "nil" omówiona
w Rozdziale 6, która jest nieprawidłową lub nieobecną wartością.

Lista cons nie jest powszechnie używaną strukturą danych w Rust. Przez większość czasu,
gdy masz listę elementów w Rust, `Vec<T>` jest lepszym wyborem do użycia.
Inne, bardziej złożone typy danych rekurencyjnych _są_ przydatne w różnych sytuacjach,
ale zaczynając od listy cons w tym rozdziale, możemy zbadać, jak boxy
pozwalają nam zdefiniować typ danych rekurencyjnych bez zbyt dużego rozproszenia.

Listing 15-2 zawiera definicję enuma dla listy cons. Zauważ, że ten kod
jeszcze się nie skompiluje, ponieważ typ `List` nie ma znanego rozmiaru, co
zademonstrujemy.

<Listing number="15-2" file-name="src/main.rs" caption="Pierwsza próba zdefiniowania enuma reprezentującego strukturę danych listy cons wartości `i32`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-02/src/main.rs:here}}
```

</Listing>

> Uwaga: Implementujemy listę cons, która przechowuje tylko wartości `i32` dla
> celów tego przykładu. Moglibyśmy ją zaimplementować używając generyków, jak
> omówiliśmy w Rozdziale 10, aby zdefiniować typ listy cons, który mógłby przechowywać wartości
> dowolnego typu.

Używanie typu `List` do przechowania listy `1, 2, 3` wyglądałoby jak kod w
Listingu 15-3.


<Listing number="15-3" file-name="src/main.rs" caption="Używanie enuma `List` do przechowania listy `1, 2, 3`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-03/src/main.rs:here}}
```

</Listing>

Pierwsza wartość `Cons` przechowuje `1` i inną wartość `List`. Ta wartość `List` jest
kolejną wartością `Cons`, która przechowuje `2` i inną wartość `List`. Ta wartość `List`
jest jeszcze jedną wartością `Cons`, która przechowuje `3` i wartość `List`, która jest w końcu
`Nil`, nierekurencyjnym wariantem, który sygnalizuje koniec listy.

Jeśli spróbujemy skompilować kod w Listingu 15-3, otrzymamy błąd pokazany w
Listingu 15-4.

<Listing number="15-4" caption="Błąd, który otrzymujemy podczas próby zdefiniowania rekurencyjnego enuma">

```console
{{#include ../listings/ch15-smart-pointers/listing-15-03/output.txt}}
```

</Listing>

Błąd pokazuje, że ten typ "ma nieskończony rozmiar". Powodem jest to, że zdefiniowaliśmy
`List` z wariantem, który jest rekurencyjny: Przechowuje inną wartość siebie
bezpośrednio. W rezultacie Rust nie może ustalić, ile miejsca potrzebuje do przechowania
wartości `List`. Rozłóżmy, dlaczego otrzymujemy ten błąd. Najpierw przyjrzymy się, jak
Rust decyduje, ile miejsca potrzebuje do przechowania wartości typu nierekurencyjnego.

#### Obliczanie rozmiaru typu nierekurencyjnego

Przypomnij sobie enum `Message`, który zdefiniowaliśmy w Listingu 6-2, gdy omawialiśmy definicje
enumów w Rozdziale 6:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

Aby określić, ile miejsca alokować dla wartości `Message`, Rust przechodzi
przez każdy z wariantów, aby zobaczyć, który wariant potrzebuje najwięcej miejsca. Rust
widzi, że `Message::Quit` nie potrzebuje żadnego miejsca, `Message::Move` potrzebuje wystarczająco
miejsca do przechowania dwóch wartości `i32` i tak dalej. Ponieważ tylko jeden wariant będzie
używany, najwięcej miejsca, jakiego wartość `Message` będzie potrzebować, to miejsce potrzebne do
przechowania największego z jej wariantów.

Porównaj to z tym, co się dzieje, gdy Rust próbuje określić, ile miejsca potrzebuje
typ rekurencyjny, taki jak enum `List` w Listingu 15-2. Kompilator zaczyna
od spojrzenia na wariant `Cons`, który przechowuje wartość typu `i32` i wartość
typu `List`. Dlatego `Cons` potrzebuje ilości miejsca równej rozmiarowi
`i32` plus rozmiar `List`. Aby ustalić, ile pamięci potrzebuje typ `List`,
kompilator patrzy na warianty, zaczynając od wariantu `Cons`.
Wariant `Cons` przechowuje wartość typu `i32` i wartość typu
`List`, i ten proces trwa w nieskończoność, jak pokazano na Rysunku 15-1.

<img alt="Nieskończona lista Cons" src="img/trpl15-01.svg" class="center" style="width: 50%;" />

<span class="caption">Rysunek 15-1: Nieskończona `List` składająca się z nieskończonych
wariantów `Cons`</span>

<!-- Old headings. Do not remove or links may break. -->

<a id="using-boxt-to-get-a-recursive-type-with-a-known-size"></a>

#### Uzyskiwanie typu rekurencyjnego o znanym rozmiarze

Ponieważ Rust nie może ustalić, ile miejsca alokować dla rekurencyjnie
zdefiniowanych typów, kompilator daje błąd z tą pomocną sugestią:

```text
help: insert some indirection (e.g., a `Box`, `Rc`, or `&`) to break the cycle
  |
2 |     Cons(i32, Box<List>),
  |               ++++    +
```

W tej sugestii _pośredniość_ oznacza, że zamiast przechowywać wartość
bezpośrednio, powinniśmy zmienić strukturę danych, aby przechowywać wartość pośrednio przez
przechowywanie wskaźnika do wartości.

Ponieważ `Box<T>` jest wskaźnikiem, Rust zawsze wie, ile miejsca potrzebuje `Box<T>`:
Rozmiar wskaźnika nie zmienia się w zależności od ilości danych, na które
wskazuje. Oznacza to, że możemy umieścić `Box<T>` wewnątrz wariantu `Cons` zamiast
innej wartości `List` bezpośrednio. `Box<T>` będzie wskazywać na następną wartość `List`,
która będzie na stercie, a nie wewnątrz wariantu `Cons`.
Koncepcyjnie nadal mamy listę, utworzoną z list przechowujących inne listy, ale
ta implementacja jest teraz bardziej jak umieszczanie elementów obok siebie,
a nie wewnątrz siebie.

Możemy zmienić definicję enuma `List` w Listingu 15-2 i użycie
`List` w Listingu 15-3 na kod w Listingu 15-5, który się skompiluje.

<Listing number="15-5" file-name="src/main.rs" caption="Definicja `List`, która używa `Box<T>`, aby mieć znany rozmiar">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-05/src/main.rs}}
```

</Listing>

Wariant `Cons` potrzebuje rozmiaru `i32` plus miejsca do przechowania danych wskaźnika boxa.
Wariant `Nil` nie przechowuje żadnych wartości, więc potrzebuje mniej miejsca na
stosie niż wariant `Cons`. Teraz wiemy, że każda wartość `List` zajmie
rozmiar `i32` plus rozmiar danych wskaźnika boxa. Używając boxa,
przerwaliśmy nieskończony, rekurencyjny łańcuch, więc kompilator może ustalić
rozmiar potrzebny do przechowania wartości `List`. Rysunek 15-2 pokazuje, jak wygląda teraz
wariant `Cons`.

<img alt="Lista Cons z Box" src="img/trpl15-02.svg" class="center" />

<span class="caption">Rysunek 15-2: `List`, która nie jest nieskończenie duża,
ponieważ `Cons` przechowuje `Box`</span>

Boxy zapewniają tylko pośredniość i alokację na stercie; nie mają żadnych
innych specjalnych możliwości, jak te, które zobaczymy z innymi typami inteligentnych wskaźników.
Nie mają również narzutu wydajnościowego, który te specjalne
możliwości powodują, więc mogą być przydatne w przypadkach takich jak lista cons, gdzie
pośredniość jest jedyną funkcją, której potrzebujemy. Przyjrzymy się więcej przypadkom użycia boxów
w Rozdziale 18.

Typ `Box<T>` jest inteligentnym wskaźnikiem, ponieważ implementuje cechę `Deref`,
która pozwala wartościom `Box<T>` być traktowanym jak referencje. Gdy wartość `Box<T>`
wychodzi poza zakres, dane na stercie, na które wskazuje box, są również czyszczone
dzięki implementacji cechy `Drop`. Te dwie cechy będą
jeszcze ważniejsze dla funkcjonalności zapewnianej przez inne typy inteligentnych wskaźników,
które omówimy w pozostałej części tego rozdziału. Zbadajmy te dwie cechy
bardziej szczegółowo.

[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
