## Metody

Metody są podobne do funkcji: Deklarujemy je za pomocą słowa kluczowego `fn` i
nazwy, mogą mieć parametry i wartość zwracaną i zawierają kod,
który jest uruchamiany, gdy metoda jest wywoływana z innego miejsca. W przeciwieństwie do funkcji,
metody są definiowane w kontekście struktury (lub enuma lub obiektu traitu,
które omówimy odpowiednio w [Rozdziale 6][enums]<!-- ignore --> i [Rozdziale
18][trait-objects]<!-- ignore -->), a ich pierwszy parametr jest
zawsze `self`, który reprezentuje instancję struktury, na której metoda jest
wywoływana.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-methods"></a>

### Składnia metod

Zmieńmy funkcję `area`, która ma instancję `Rectangle` jako parametr,
i zamiast tego stwórzmy metodę `area` zdefiniowaną na strukturze `Rectangle`, jak pokazano
w Listingu 5-13.

<Listing number="5-13" file-name="src/main.rs" caption="Definiowanie metody `area` na strukturze `Rectangle`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-13/src/main.rs}}
```

</Listing>

Aby zdefiniować funkcję w kontekście `Rectangle`, zaczynamy blok `impl`
(implementacja) dla `Rectangle`. Wszystko w tym bloku `impl`
będzie powiązane z typem `Rectangle`. Następnie przenosimy funkcję `area`
wewnątrz nawiasów klamrowych `impl` i zmieniamy pierwszy (i w tym przypadku jedyny)
parametr na `self` w sygnaturze i wszędzie w ciele. W
`main`, gdzie wywołaliśmy funkcję `area` i przekazaliśmy `rect1` jako argument,
możemy zamiast tego użyć _składni metody_, aby wywołać metodę `area` na naszej instancji `Rectangle`.
Składnia metody idzie po instancji: Dodajemy kropkę, po której następuje
nazwa metody, nawiasy i wszelkie argumenty.

W sygnaturze dla `area` używamy `&self` zamiast `rectangle: &Rectangle`.
`&self` jest w rzeczywistości skrótem dla `self: &Self`. W bloku `impl` typ
`Self` jest aliasem dla typu, dla którego jest blok `impl`. Metody muszą
mieć parametr o nazwie `self` typu `Self` jako pierwszy parametr, więc Rust
pozwala ci skrócić to tylko nazwą `self` w miejscu pierwszego parametru.
Zauważ, że nadal musimy użyć `&` przed skrótem `self`, aby
wskazać, że ta metoda wypożycza instancję `Self`, tak jak zrobiliśmy w
`rectangle: &Rectangle`. Metody mogą przejąć własność `self`, wypożyczyć `self`
niemutowalnie, jak zrobiliśmy tutaj, lub wypożyczyć `self` mutowalnie, tak jak mogą każdy
inny parametr.

Wybraliśmy `&self` tutaj z tego samego powodu, dla którego użyliśmy `&Rectangle` w wersji
funkcji: Nie chcemy przejąć własności i chcemy tylko odczytać dane w
strukturze, a nie do niej pisać. Gdybyśmy chcieli zmienić instancję, na której
wywołaliśmy metodę, jako część tego, co metoda robi, użylibyśmy `&mut self` jako
pierwszego parametru. Posiadanie metody, która przejmuje własność instancji przez
użycie tylko `self` jako pierwszego parametru, jest rzadkie; ta technika jest zwykle
używana, gdy metoda przekształca `self` w coś innego i chcesz
zapobiec wywołującemu używaniu oryginalnej instancji po transformacji.

Głównym powodem używania metod zamiast funkcji, oprócz
zapewnienia składni metody i nie konieczności powtarzania typu `self` w
sygnaturze każdej metody, jest organizacja. Umieściliśmy wszystkie rzeczy, które możemy zrobić
z instancją typu, w jednym bloku `impl`, zamiast zmuszać przyszłych użytkowników
naszego kodu do szukania możliwości `Rectangle` w różnych miejscach w
bibliotece, którą dostarczamy.

Zauważ, że możemy wybrać nadanie metodzie tej samej nazwy co jedno z pól struktury.
Na przykład możemy zdefiniować metodę na `Rectangle`, która również nazywa się
`width`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-06-method-field-interaction/src/main.rs:here}}
```

</Listing>

Tutaj wybieramy, aby metoda `width` zwracała `true`, jeśli wartość w
polu `width` instancji jest większa niż `0`, i `false`, jeśli wartość wynosi
`0`: Możemy użyć pola w metodzie o tej samej nazwie w dowolnym celu. W
`main`, gdy podążamy za `rect1.width` nawiasami, Rust wie, że mamy na myśli
metodę `width`. Gdy nie używamy nawiasów, Rust wie, że mamy na myśli pole
`width`.

Często, ale nie zawsze, gdy nadajemy metodzie tę samą nazwę co pole, chcemy,
aby tylko zwracała wartość w polu i nic więcej nie robiła. Metody takie jak ta
są nazywane _getterami_, a Rust nie implementuje ich automatycznie dla pól
struktur, jak robią to niektóre inne języki. Gettery są przydatne, ponieważ możesz uczynić
pole prywatnym, ale metodę publiczną, a tym samym umożliwić dostęp tylko do odczytu do tego
pola jako część publicznego API typu. Omówimy, czym są publiczne i prywatne
oraz jak oznaczyć pole lub metodę jako publiczną lub prywatną w [Rozdziale
7][public]<!-- ignore -->.

> ### Gdzie jest operator `->`?
>
> W C i C++ dwa różne operatory są używane do wywoływania metod: Używasz
> `.`, jeśli wywołujesz metodę bezpośrednio na obiekcie, i `->`, jeśli
> wywołujesz metodę na wskaźniku do obiektu i musisz najpierw zdereferencjonować
> wskaźnik. Innymi słowy, jeśli `object` jest wskaźnikiem,
> `object->something()` jest podobne do `(*object).something()`.
>
> Rust nie ma odpowiednika operatora `->`; zamiast tego Rust ma
> funkcję o nazwie _automatyczne referencjonowanie i dereferencjonowanie_. Wywoływanie metod jest
> jednym z niewielu miejsc w Rust z tym zachowaniem.
>
> Oto jak to działa: Gdy wywołujesz metodę za pomocą `object.something()`, Rust
> automatycznie dodaje `&`, `&mut` lub `*`, aby `object` pasował do
> sygnatury metody. Innymi słowy, następujące są takie same:
>
> <!-- CAN'T EXTRACT SEE BUG https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust
> # #[derive(Debug,Copy,Clone)]
> # struct Point {
> #     x: f64,
> #     y: f64,
> # }
> #
> # impl Point {
> #    fn distance(&self, other: &Point) -> f64 {
> #        let x_squared = f64::powi(other.x - self.x, 2);
> #        let y_squared = f64::powi(other.y - self.y, 2);
> #
> #        f64::sqrt(x_squared + y_squared)
> #    }
> # }
> # let p1 = Point { x: 0.0, y: 0.0 };
> # let p2 = Point { x: 5.0, y: 6.5 };
> p1.distance(&p2);
 (&p1).distance(&p2);
> ```
>
> Pierwszy wygląda znacznie czyściej. To automatyczne zachowanie referencjonowania działa,
> ponieważ metody mają jasnego odbiorcę—typ `self`. Mając odbiorcę
> i nazwę metody, Rust może definitywnie ustalić, czy metoda
> czyta (`&self`), mutuje (`&mut self`), czy konsumuje (`self`). Fakt,
> że Rust czyni wypożyczanie niejawnym dla odbiorców metod, jest dużą częścią
> czynienia własności ergonomiczną w praktyce.

### Metody z większą liczbą parametrów

Poćwiczmy używanie metod przez zaimplementowanie drugiej metody na strukturze `Rectangle`.
Tym razem chcemy, aby instancja `Rectangle` przyjęła inną instancję
`Rectangle` i zwróciła `true`, jeśli drugi `Rectangle` może zmieścić się całkowicie
w `self` (pierwszym `Rectangle`); w przeciwnym razie powinna zwrócić `false`.
To znaczy, gdy zdefiniujemy metodę `can_hold`, chcemy móc napisać
program pokazany w Listingu 5-14.

<Listing number="5-14" file-name="src/main.rs" caption="Używanie jeszcze nienapisa nej metody `can_hold`">

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-14/src/main.rs}}
```

</Listing>

Oczekiwane wyjście wyglądałoby następująco, ponieważ oba wymiary
`rect2` są mniejsze niż wymiary `rect1`, ale `rect3` jest szerszy niż
`rect1`:

```text
Can rect1 hold rect2? true
Can rect1 hold rect3? false
```

Wiemy, że chcemy zdefiniować metodę, więc będzie w bloku `impl Rectangle`.
Nazwa metody będzie `can_hold` i przyjmie niemutowalne wypożyczenie
innego `Rectangle` jako parametr. Możemy powiedzieć, jaki będzie typ
parametru, patrząc na kod, który wywołuje metodę:
`rect1.can_hold(&rect2)` przekazuje `&rect2`, które jest niemutowalnym wypożyczeniem
`rect2`, instancji `Rectangle`. To ma sens, ponieważ musimy tylko
odczytać `rect2` (a nie pisać, co oznaczałoby, że potrzebowalibyśmy mutowalnego wypożyczenia),
i chcemy, aby `main` zachowało własność `rect2`, abyśmy mogli użyć go ponownie
po wywołaniu metody `can_hold`. Wartość zwracana `can_hold` będzie
wartością logiczną, a implementacja sprawdzi, czy szerokość i wysokość
`self` są większe niż szerokość i wysokość innego `Rectangle`,
odpowiednio. Dodajmy nową metodę `can_hold` do bloku `impl` z
Listingu 5-13, pokazanego w Listingu 5-15.

<Listing number="5-15" file-name="src/main.rs" caption="Implementowanie metody `can_hold` na `Rectangle`, która przyjmuje inną instancję `Rectangle` jako parametr">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-15/src/main.rs:here}}
```

</Listing>

Gdy uruchomimy ten kod z funkcją `main` w Listingu 5-14, otrzymamy nasze
pożądane wyjście. Metody mogą przyjmować wiele parametrów, które dodajemy do
sygnatury po parametrze `self`, a te parametry działają tak samo jak
parametry w funkcjach.

### Funkcje powiązane

Wszystkie funkcje zdefiniowane w bloku `impl` są nazywane _funkcjami powiązanymi_,
ponieważ są powiązane z typem nazwanym po `impl`. Możemy definiować
funkcje powiązane, które nie mają `self` jako pierwszego parametru (a więc
nie są metodami), ponieważ nie potrzebują instancji typu do pracy.
Używaliśmy już jednej takiej funkcji: funkcji `String::from`, która jest
zdefiniowana na typie `String`.

Funkcje powiązane, które nie są metodami, są często używane dla konstruktorów, które
zwrócą nową instancję struktury. Są one często nazywane `new`, ale
`new` nie jest specjalną nazwą i nie jest wbudowane w język. Na przykład
moglibyśmy wybrać dostarczenie funkcji powiązanej o nazwie `square`, która miałaby
jeden parametr wymiaru i użyłaby go jako szerokości i wysokości, czyniąc w ten sposób
łatwiejszym utworzenie kwadratowego `Rectangle` zamiast konieczności określenia tej samej
wartości dwa razy:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-03-associated-functions/src/main.rs:here}}
```

Słowa kluczowe `Self` w typie zwracanym i w ciele funkcji są
aliasami dla typu, który pojawia się po słowie kluczowym `impl`, którym w tym przypadku
jest `Rectangle`.

Aby wywołać tę funkcję powiązaną, używamy składni `::` z nazwą struktury;
`let sq = Rectangle::square(3);` jest przykładem. Ta funkcja jest przestrzennie nazwana przez
strukturę: Składnia `::` jest używana zarówno dla funkcji powiązanych, jak i
przestrzeni nazw tworzonych przez moduły. Omówimy moduły w [Rozdziale
7][modules]<!-- ignore -->.

### Wiele bloków `impl`

Każda struktura może mieć wiele bloków `impl`. Na przykład Listing
5-15 jest równoważny kodowi pokazanemu w Listingu 5-16, który ma każdą metodę w
swoim własnym bloku `impl`.

<Listing number="5-16" caption="Przepisywanie Listingu 5-15 używając wielu bloków `impl`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-16/src/main.rs:here}}
```

</Listing>

Nie ma powodu, aby rozdzielać te metody na wiele bloków `impl` tutaj,
ale to jest poprawna składnia. Zobaczymy przypadek, w którym wiele bloków `impl` jest
przydatnych w Rozdziale 10, gdzie omówimy typy generyczne i traity.

## Podsumowanie

Struktury pozwalają ci tworzyć niestandardowe typy, które są znaczące dla twojej domeny. Przez
używanie struktur możesz utrzymywać powiązane fragmenty danych połączone ze sobą
i nazwać każdy fragment, aby uczynić twój kod jasnym. W blokach `impl` możesz definiować
funkcje, które są powiązane z twoim typem, a metody są rodzajem
funkcji powiązanej, która pozwala ci określić zachowanie, które mają instancje twoich
struktur.

Ale struktury nie są jedynym sposobem, w jaki możesz tworzyć niestandardowe typy: Przejdźmy do
funkcji enumów Rusta, aby dodać kolejne narzędzie do twojego zestawu narzędzi.

[enums]: ch06-00-enums.html
[trait-objects]: ch18-02-trait-objects.md
[public]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
