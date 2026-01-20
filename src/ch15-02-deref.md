<!-- Old headings. Do not remove or links may break. -->

<a id="treating-smart-pointers-like-regular-references-with-the-deref-trait"></a>
<a id="treating-smart-pointers-like-regular-references-with-deref"></a>

## Traktowanie inteligentnych wskaźników jak zwykłych referencji

Implementacja cechy `Deref` pozwala dostosować zachowanie
_operatora dereferencji_ `*` (nie mylić z operatorem mnożenia lub glob).
Implementując `Deref` w taki sposób, że inteligentny wskaźnik może być
traktowany jak zwykła referencja, możesz pisać kod, który operuje na
referencjach i używać tego kodu również z inteligentnymi wskaźnikami.

Najpierw przyjrzyjmy się, jak operator dereferencji działa ze zwykłymi referencjami.
Następnie spróbujemy zdefiniować niestandardowy typ, który zachowuje się jak `Box<T>` i zobaczymy, dlaczego
operator dereferencji nie działa jak referencja na naszym nowo zdefiniowanym
typie. Zbadamy, jak implementacja cechy `Deref` umożliwia
inteligentnym wskaźnikom działanie w sposób podobny do referencji. Następnie przyjrzymy się
funkcji koercji deref w Rust i jak pozwala nam pracować z referencjami lub
inteligentnymi wskaźnikami.

<!-- Old headings. Do not remove or links may break. -->

<a id="following-the-pointer-to-the-value-with-the-dereference-operator"></a>
<a id="following-the-pointer-to-the-value"></a>

### Podążanie za referencją do wartości

Zwykła referencja to typ wskaźnika, a jednym ze sposobów myślenia o wskaźniku jest
jako o strzałce do wartości przechowywanej gdzie indziej. W Listingu 15-6 tworzymy
referencję do wartości `i32`, a następnie używamy operatora dereferencji, aby podążyć za
referencją do wartości.

<Listing number="15-6" file-name="src/main.rs" caption="Używanie operatora dereferencji do podążania za referencją do wartości `i32`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-06/src/main.rs}}
```

</Listing>

Zmienna `x` przechowuje wartość `i32` równą `5`. Ustawiamy `y` jako referencję do
`x`. Możemy stwierdzić, że `x` jest równe `5`. Jednak jeśli chcemy wykonać
asercję o wartości w `y`, musimy użyć `*y`, aby podążyć za referencją
do wartości, na którą wskazuje (stąd _dereferencja_), aby kompilator mógł
porównać rzeczywistą wartość. Gdy zdereferencjonujemy `y`, mamy dostęp do
wartości całkowitej, na którą wskazuje `y`, którą możemy porównać z `5`.

Gdybyśmy spróbowali napisać `assert_eq!(5, y);` zamiast tego, otrzymalibyśmy ten błąd
kompilacji:

```console
{{#include ../listings/ch15-smart-pointers/output-only-01-comparing-to-reference/output.txt}}
```

Porównywanie liczby i referencji do liczby nie jest dozwolone, ponieważ są to
różne typy. Musimy użyć operatora dereferencji, aby podążyć za referencją
do wartości, na którą wskazuje.

### Używanie `Box<T>` jak referencji

Możemy przepisać kod w Listingu 15-6, aby użyć `Box<T>` zamiast
referencji; operator dereferencji użyty na `Box<T>` w Listingu 15-7
działa w taki sam sposób jak operator dereferencji użyty na referencji w
Listingu 15-6.

<Listing number="15-7" file-name="src/main.rs" caption="Używanie operatora dereferencji na `Box<i32>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-07/src/main.rs}}
```

</Listing>

Główna różnica między Listingiem 15-7 a Listingiem 15-6 polega na tym, że tutaj ustawiamy
`y` jako instancję boxa wskazującego na skopiowaną wartość `x`, a nie
referencję wskazującą na wartość `x`. W ostatniej asercji możemy użyć
operatora dereferencji, aby podążyć za wskaźnikiem boxa w taki sam sposób, jak zrobiliśmy,
gdy `y` było referencją. Następnie zbadamy, co jest specjalnego w `Box<T>`,
co umożliwia nam użycie operatora dereferencji przez zdefiniowanie własnego typu boxa.

### Definiowanie własnego inteligentnego wskaźnika

Zbudujmy typ opakowujący podobny do typu `Box<T>` dostarczonego przez
bibliotekę standardową, aby doświadczyć, jak typy inteligentnych wskaźników zachowują się inaczej niż
referencje domyślnie. Następnie przyjrzymy się, jak dodać możliwość użycia
operatora dereferencji.

> Uwaga: Jest jedna duża różnica między typem `MyBox<T>`, który zamierzamy
> zbudować, a prawdziwym `Box<T>`: Nasza wersja nie będzie przechowywać swoich danych na stercie.
> Skupiamy ten przykład na `Deref`, więc miejsce, gdzie dane są faktycznie przechowywane,
> jest mniej ważne niż zachowanie podobne do wskaźnika.

Typ `Box<T>` jest ostatecznie zdefiniowany jako struktura krotkowa z jednym elementem, więc
Listing 15-8 definiuje typ `MyBox<T>` w ten sam sposób. Zdefiniujemy również
funkcję `new`, aby dopasować funkcję `new` zdefiniowaną na `Box<T>`.

<Listing number="15-8" file-name="src/main.rs" caption="Definiowanie typu `MyBox<T>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-08/src/main.rs:here}}
```

</Listing>

Definiujemy strukturę o nazwie `MyBox` i deklarujemy parametr generyczny `T`, ponieważ
chcemy, aby nasz typ przechowywał wartości dowolnego typu. Typ `MyBox` to struktura krotkowa
z jednym elementem typu `T`. Funkcja `MyBox::new` przyjmuje jeden parametr
typu `T` i zwraca instancję `MyBox`, która przechowuje przekazaną wartość.

Spróbujmy dodać funkcję `main` z Listingu 15-7 do Listingu 15-8 i
zmienić ją, aby używała typu `MyBox<T>`, który zdefiniowaliśmy, zamiast `Box<T>`. Kod
w Listingu 15-9 się nie skompiluje, ponieważ Rust nie wie, jak
zdereferencjonować `MyBox`.

<Listing number="15-9" file-name="src/main.rs" caption="Próba użycia `MyBox<T>` w taki sam sposób, jak używaliśmy referencji i `Box<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-09/src/main.rs:here}}
```

</Listing>

Oto wynikowy błąd kompilacji:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-09/output.txt}}
```

Nasz typ `MyBox<T>` nie może być zdereferencjonowany, ponieważ nie zaimplementowaliśmy tej
możliwości na naszym typie. Aby umożliwić dereferencję za pomocą operatora `*`,
implementujemy cechę `Deref`.

<!-- Old headings. Do not remove or links may break. -->

<a id="treating-a-type-like-a-reference-by-implementing-the-deref-trait"></a>

### Implementacja cechy `Deref`

Jak omówiono w ["Implementacji cechy na typie"][impl-trait]<!-- ignore --> w
Rozdziale 10, aby zaimplementować cechę, musimy dostarczyć implementacje dla
wymaganych metod cechy. Cecha `Deref`, dostarczona przez bibliotekę standardową,
wymaga od nas zaimplementowania jednej metody o nazwie `deref`, która pożycza `self` i
zwraca referencję do wewnętrznych danych. Listing 15-10 zawiera implementację
`Deref` do dodania do definicji `MyBox<T>`.

<Listing number="15-10" file-name="src/main.rs" caption="Implementacja `Deref` na `MyBox<T>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-10/src/main.rs:here}}
```

</Listing>

Składnia `type Target = T;` definiuje typ skojarzony dla cechy `Deref`
do użycia. Typy skojarzone to nieco inny sposób deklarowania parametru generycznego,
ale nie musisz się nimi martwić na razie; omówimy je bardziej
szczegółowo w Rozdziale 20.

Wypełniamy ciało metody `deref` za pomocą `&self.0`, aby `deref`
zwracała referencję do wartości, do której chcemy uzyskać dostęp za pomocą operatora `*`;
przypomnij sobie z ["Tworzenia różnych typów za pomocą struktur krotkowych"][tuple-structs]<!--
ignore --> w Rozdziale 5, że `.0` uzyskuje dostęp do pierwszej wartości w strukturze krotkowej.
Funkcja `main` w Listingu 15-9, która wywołuje `*` na wartości `MyBox<T>`, teraz
się kompiluje, a asercje przechodzą!

Bez cechy `Deref` kompilator może tylko dereferencjonować referencje `&`.
Metoda `deref` daje kompilatorowi możliwość wzięcia wartości dowolnego typu,
który implementuje `Deref`, i wywołania metody `deref`, aby uzyskać referencję,
którą wie, jak zdereferencjonować.

Gdy wprowadziliśmy `*y` w Listingu 15-9, za kulisami Rust faktycznie uruchomił ten
kod:

```rust,ignore
*(y.deref())
```

Rust zastępuje operator `*` wywołaniem metody `deref`, a następnie
zwykłą dereferencją, abyśmy nie musieli myśleć o tym, czy musimy
wywołać metodę `deref`. Ta funkcja Rusta pozwala nam pisać kod, który działa
identycznie, niezależnie od tego, czy mamy zwykłą referencję, czy typ, który implementuje
`Deref`.

Powodem, dla którego metoda `deref` zwraca referencję do wartości, i że
zwykła dereferencja poza nawiasami w `*(y.deref())` jest nadal konieczna,
ma związek z systemem własności. Gdyby metoda `deref` zwracała wartość
bezpośrednio zamiast referencji do wartości, wartość zostałaby przeniesiona z
`self`. Nie chcemy przejmować własności wewnętrznej wartości wewnątrz `MyBox<T>` w
tym przypadku ani w większości przypadków, gdy używamy operatora dereferencji.

Zauważ, że operator `*` jest zastępowany wywołaniem metody `deref`, a
następnie wywołaniem operatora `*` tylko raz, za każdym razem, gdy używamy `*` w naszym kodzie.
Ponieważ podstawienie operatora `*` nie rekuruje w nieskończoność,
kończymy z danymi typu `i32`, które pasują do `5` w `assert_eq!` w
Listingu 15-9.

<!-- Old headings. Do not remove or links may break. -->

<a id="implicit-deref-coercions-with-functions-and-methods"></a>
<a id="using-deref-coercions-in-functions-and-methods"></a>

### Używanie koercji deref w funkcjach i metodach

_Koercja deref_ konwertuje referencję do typu, który implementuje cechę `Deref`,
na referencję do innego typu. Na przykład koercja deref może przekonwertować
`&String` na `&str`, ponieważ `String` implementuje cechę `Deref` w taki sposób, że
zwraca `&str`. Koercja deref to wygoda, którą Rust wykonuje na argumentach
funkcji i metod, i działa tylko na typach, które implementują cechę `Deref`.
Dzieje się automatycznie, gdy przekazujemy referencję do wartości określonego typu
jako argument do funkcji lub metody, która nie pasuje do typu parametru
w definicji funkcji lub metody. Sekwencja wywołań metody `deref`
konwertuje typ, który dostarczyliśmy, na typ, którego potrzebuje parametr.

Koercja deref została dodana do Rusta, aby programiści piszący wywołania funkcji i
metod nie musieli dodawać tylu jawnych referencji i dereferencji
za pomocą `&` i `*`. Funkcja koercji deref pozwala nam również pisać więcej kodu, który
może działać zarówno dla referencji, jak i inteligentnych wskaźników.

Aby zobaczyć koercję deref w akcji, użyjmy typu `MyBox<T>`, który zdefiniowaliśmy w
Listingu 15-8, a także implementacji `Deref`, którą dodaliśmy w Listingu
15-10. Listing 15-11 pokazuje definicję funkcji, która ma parametr wycinka ciągu.

<Listing number="15-11" file-name="src/main.rs" caption="Funkcja `hello`, która ma parametr `name` typu `&str`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-11/src/main.rs:here}}
```

</Listing>

Możemy wywołać funkcję `hello` z wycinkiem ciągu jako argumentem, takim jak
`hello("Rust");`, na przykład. Koercja deref umożliwia wywołanie `hello`
z referencją do wartości typu `MyBox<String>`, jak pokazano w Listingu 15-12.

<Listing number="15-12" file-name="src/main.rs" caption="Wywoływanie `hello` z referencją do wartości `MyBox<String>`, co działa dzięki koercji deref">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-12/src/main.rs:here}}
```

</Listing>

Tutaj wywołujemy funkcję `hello` z argumentem `&m`, który jest
referencją do wartości `MyBox<String>`. Ponieważ zaimplementowaliśmy cechę `Deref`
na `MyBox<T>` w Listingu 15-10, Rust może przekształcić `&MyBox<String>` w `&String`
przez wywołanie `deref`. Biblioteka standardowa dostarcza implementację `Deref`
na `String`, która zwraca wycinek ciągu, i jest to w dokumentacji API
dla `Deref`. Rust wywołuje `deref` ponownie, aby przekształcić `&String` w `&str`, co
pasuje do definicji funkcji `hello`.

Gdyby Rust nie implementował koercji deref, musielibyśmy napisać kod w
Listingu 15-13 zamiast kodu w Listingu 15-12, aby wywołać `hello` z wartością
typu `&MyBox<String>`.

<Listing number="15-13" file-name="src/main.rs" caption="Kod, który musielibyśmy napisać, gdyby Rust nie miał koercji deref">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-13/src/main.rs:here}}
```

</Listing>

`(*m)` dereferencjonuje `MyBox<String>` do `String`. Następnie `&` i
`[..]` biorą wycinek ciągu `String`, który jest równy całemu ciągowi, aby
dopasować sygnaturę `hello`. Ten kod bez koercji deref jest trudniejszy do
czytania, pisania i zrozumienia ze wszystkimi tymi symbolami. Koercja deref
pozwala Rustowi obsługiwać te konwersje dla nas automatycznie.

Gdy cecha `Deref` jest zdefiniowana dla zaangażowanych typów, Rust przeanalizuje
typy i użyje `Deref::deref` tyle razy, ile to konieczne, aby uzyskać referencję
pasującą do typu parametru. Liczba razy, gdy `Deref::deref` musi być
wstawione, jest rozwiązywana w czasie kompilacji, więc nie ma kary wydajnościowej w czasie wykonania za
wykorzystanie koercji deref!

<!-- Old headings. Do not remove or links may break. -->

<a id="how-deref-coercion-interacts-with-mutability"></a>

### Obsługa koercji deref z mutowalnymi referencjami

Podobnie jak używasz cechy `Deref` do nadpisania operatora `*` na
niemutowalnych referencjach, możesz użyć cechy `DerefMut` do nadpisania operatora `*`
na mutowalnych referencjach.

Rust wykonuje koercję deref, gdy znajduje typy i implementacje cech w trzech
przypadkach:

1. Z `&T` do `&U`, gdy `T: Deref<Target=U>`
2. Z `&mut T` do `&mut U`, gdy `T: DerefMut<Target=U>`
3. Z `&mut T` do `&U`, gdy `T: Deref<Target=U>`

Pierwsze dwa przypadki są takie same, z wyjątkiem tego, że drugi implementuje mutowalność.
Pierwszy przypadek stwierdza, że jeśli masz `&T`, a `T` implementuje `Deref` do
jakiegoś typu `U`, możesz uzyskać `&U` transparentnie. Drugi przypadek stwierdza, że
ta sama koercja deref dzieje się dla mutowalnych referencji.

Trzeci przypadek jest trudniejszy: Rust również wymusi mutowalną referencję na
niemutowalną. Ale odwrotność _nie_ jest możliwa: Niemutowalne referencje nigdy
nie będą wymuszane na mutowalne referencje. Ze względu na zasady pożyczania, jeśli masz
mutowalną referencję, ta mutowalna referencja musi być jedyną referencją do tych
danych (w przeciwnym razie program by się nie skompilował). Konwersja jednej mutowalnej
referencji na jedną niemutowalną referencję nigdy nie złamie zasad pożyczania.
Konwersja niemutowalnej referencji na mutowalną referencję wymagałaby, aby
początkowa niemutowalna referencja była jedyną niemutowalną referencją do tych danych, ale
zasady pożyczania tego nie gwarantują. Dlatego Rust nie może założyć,
że konwersja niemutowalnej referencji na mutowalną referencję jest
możliwa.

[impl-trait]: ch10-02-traits.html#implementing-a-trait-on-a-type
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
