## Definiowanie i instancjonowanie struktur

Struktury są podobne do krotek, omówionych w sekcji ["Typ krotka"][tuples]<!--
ignore -->, ponieważ obie przechowują wiele powiązanych wartości. Jak krotki,
części struktury mogą być różnych typów. W przeciwieństwie do krotek, w strukturze
nazwiesz każdy fragment danych, więc jest jasne, co oznaczają wartości. Dodanie tych
nazw oznacza, że struktury są bardziej elastyczne niż krotki: Nie musisz polegać
na kolejności danych, aby określić lub uzyskać dostęp do wartości instancji.

Aby zdefiniować strukturę, wpisujemy słowo kluczowe `struct` i nazywamy całą strukturę.
Nazwa struktury powinna opisywać znaczenie fragmentów danych, które są
grupowane razem. Następnie, wewnątrz nawiasów klamrowych, definiujemy nazwy i typy
fragmentów danych, które nazywamy _polami_. Na przykład Listing 5-1 pokazuje
strukturę, która przechowuje informacje o koncie użytkownika.

<Listing number="5-1" file-name="src/main.rs" caption="Definicja struktury `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-01/src/main.rs:here}}
```

</Listing>

Aby użyć struktury po jej zdefiniowaniu, tworzymy _instancję_ tej struktury
przez określenie konkretnych wartości dla każdego z pól. Tworzymy instancję przez
podanie nazwy struktury, a następnie dodajemy nawiasy klamrowe zawierające pary _`klucz:
wartość`_, gdzie klucze są nazwami pól, a wartości są
danymi, które chcemy przechować w tych polach. Nie musimy określać pól w
tej samej kolejności, w jakiej zadeklarowaliśmy je w strukturze. Innymi słowy,
definicja struktury jest jak ogólny szablon dla typu, a instancje wypełniają
ten szablon konkretnymi danymi, aby stworzyć wartości tego typu. Na
przykład możemy zadeklarować konkretnego użytkownika, jak pokazano w Listingu 5-2.

<Listing number="5-2" file-name="src/main.rs" caption="Tworzenie instancji struktury `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-02/src/main.rs:here}}
```

</Listing>

Aby uzyskać konkretną wartość ze struktury, używamy notacji kropkowej. Na przykład, aby
uzyskać dostęp do adresu e-mail tego użytkownika, używamy `user1.email`. Jeśli instancja jest
mutowalna, możemy zmienić wartość używając notacji kropkowej i przypisując do
konkretnego pola. Listing 5-3 pokazuje, jak zmienić wartość w polu `email`
mutowalnej instancji `User`.

<Listing number="5-3" file-name="src/main.rs" caption="Zmiana wartości w polu `email` instancji `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-03/src/main.rs:here}}
```

</Listing>

Zauważ, że cała instancja musi być mutowalna; Rust nie pozwala nam oznaczyć
tylko niektórych pól jako mutowalne. Jak z każdym wyrażeniem, możemy skonstruować nową
instancję struktury jako ostatnie wyrażenie w ciele funkcji, aby
niejawnie zwrócić tę nową instancję.

Listing 5-4 pokazuje funkcję `build_user`, która zwraca instancję `User` z
podanym e-mailem i nazwą użytkownika. Pole `active` otrzymuje wartość `true`, a
`sign_in_count` otrzymuje wartość `1`.

<Listing number="5-4" file-name="src/main.rs" caption="Funkcja `build_user`, która przyjmuje e-mail i nazwę użytkownika i zwraca instancję `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-04/src/main.rs:here}}
```

</Listing>

Ma sens nazywanie parametrów funkcji tą samą nazwą co pola struktury,
ale konieczność powtarzania nazw pól `email` i `username` oraz
zmiennych jest trochę żmudna. Gdyby struktura miała więcej pól, powtarzanie każdej nazwy
byłoby jeszcze bardziej irytujące. Na szczęście jest wygodny skrót!

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-field-init-shorthand-when-variables-and-fields-have-the-same-name"></a>

### Używanie skrótu inicjalizacji pola

Ponieważ nazwy parametrów i nazwy pól struktury są dokładnie takie same w
Listingu 5-4, możemy użyć składni _skrótu inicjalizacji pola_, aby przepisać
`build_user` tak, aby zachowywała się dokładnie tak samo, ale nie miała
powtórzenia `username` i `email`, jak pokazano w Listingu 5-5.

<Listing number="5-5" file-name="src/main.rs" caption="Funkcja `build_user`, która używa skrótu inicjalizacji pola, ponieważ parametry `username` i `email` mają taką samą nazwę jak pola struktury">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-05/src/main.rs:here}}
```

</Listing>

Tutaj tworzymy nową instancję struktury `User`, która ma pole
o nazwie `email`. Chcemy ustawić wartość pola `email` na wartość w
parametrze `email` funkcji `build_user`. Ponieważ pole `email` i
parametr `email` mają tę samą nazwę, musimy tylko napisać `email` zamiast
`email: email`.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-instances-from-other-instances-with-struct-update-syntax"></a>

### Tworzenie instancji za pomocą składni aktualizacji struktury

Często przydatne jest utworzenie nowej instancji struktury, która zawiera większość
wartości z innej instancji tego samego typu, ale zmienia niektóre z nich.
Możesz to zrobić używając składni aktualizacji struktury.

Najpierw w Listingu 5-6 pokazujemy, jak utworzyć nową instancję `User` w `user2` w
zwykły sposób, bez składni aktualizacji. Ustawiamy nową wartość dla `email`, ale
poza tym używamy tych samych wartości z `user1`, które utworzyliśmy w Listingu 5-2.

<Listing number="5-6" file-name="src/main.rs" caption="Tworzenie nowej instancji `User` używając wszystkich oprócz jednej wartości z `user1`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-06/src/main.rs:here}}
```

</Listing>

Używając składni aktualizacji struktury, możemy osiągnąć ten sam efekt z mniejszą ilością kodu, jak
pokazano w Listingu 5-7. Składnia `..` określa, że pozostałe pola, które nie są
jawnie ustawione, powinny mieć tę samą wartość co pola w podanej instancji.

<Listing number="5-7" file-name="src/main.rs" caption="Używanie składni aktualizacji struktury do ustawienia nowej wartości `email` dla instancji `User`, ale użycia reszty wartości z `user1`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-07/src/main.rs:here}}
```

</Listing>

Kod w Listingu 5-7 również tworzy instancję w `user2`, która ma
inną wartość dla `email`, ale ma te same wartości dla pól `username`,
`active` i `sign_in_count` z `user1`. `..user1` musi być na końcu,
aby określić, że wszystkie pozostałe pola powinny otrzymać swoje wartości z
odpowiednich pól w `user1`, ale możemy wybrać określenie wartości dla tylu
pól, ile chcemy, w dowolnej kolejności, niezależnie od kolejności pól w
definicji struktury.

Zauważ, że składnia aktualizacji struktury używa `=` jak przypisanie; dzieje się tak, ponieważ
przenosi dane, tak jak widzieliśmy w sekcji ["Zmienne i dane wchodzące w interakcję przez przeniesienie"][move]<!-- ignore -->. W tym przykładzie nie możemy już używać
`user1` po utworzeniu `user2`, ponieważ `String` w polu `username`
`user1` został przeniesiony do `user2`. Gdybyśmy dali `user2` nowe wartości `String` dla
zarówno `email`, jak i `username`, a tym samym użyli tylko wartości `active` i `sign_in_count`
z `user1`, wtedy `user1` byłby nadal poprawny po utworzeniu `user2`.
Zarówno `active`, jak i `sign_in_count` są typami, które implementują trait `Copy`, więc
zachowanie, które omówiliśmy w sekcji ["Dane tylko na stosie: Copy"][copy]<!-- ignore -->
miałoby zastosowanie. Możemy również nadal używać `user1.email` w tym przykładzie,
ponieważ jego wartość nie została przeniesiona z `user1`.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-tuple-structs-without-named-fields-to-create-different-types"></a>

### Tworzenie różnych typów za pomocą struktur krotkowych

Rust również wspiera struktury, które wyglądają podobnie do krotek, nazywane _strukturami krotkowymi_.
Struktury krotkowe mają dodatkowe znaczenie, które zapewnia nazwa struktury, ale nie mają
nazw powiązanych z ich polami; raczej mają tylko typy
pól. Struktury krotkowe są przydatne, gdy chcesz nadać całej krotce nazwę
i uczynić krotkę innym typem niż inne krotki, oraz gdy nazywanie każdego
pola jak w zwykłej strukturze byłoby rozwlekłe lub zbędne.

Aby zdefiniować strukturę krotkową, zacznij od słowa kluczowego `struct` i nazwy struktury,
po której następują typy w krotce. Na przykład tutaj definiujemy i używamy dwóch
struktur krotkowych o nazwach `Color` i `Point`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-01-tuple-structs/src/main.rs}}
```

</Listing>

Zauważ, że wartości `black` i `origin` są różnymi typami, ponieważ są
instancjami różnych struktur krotkowych. Każda struktura, którą definiujesz, jest własnym typem,
nawet jeśli pola wewnątrz struktury mogą mieć te same typy. Na
przykład funkcja, która przyjmuje parametr typu `Color`, nie może przyjąć
`Point` jako argumentu, nawet jeśli oba typy składają się z trzech wartości `i32`.
Poza tym instancje struktur krotkowych są podobne do krotek w tym, że możesz
je destrukturyzować na ich poszczególne części i możesz użyć `.`, po którym
następuje indeks, aby uzyskać dostęp do pojedynczej wartości. W przeciwieństwie do krotek, struktury krotkowe
wymagają nazwania typu struktury podczas destrukturyzacji. Na
przykład napisalibyśmy `let Point(x, y, z) = origin;`, aby destrukturyzować
wartości w punkcie `origin` na zmienne o nazwach `x`, `y` i `z`.

<!-- Old headings. Do not remove or links may break. -->

<a id="unit-like-structs-without-any-fields"></a>

### Definiowanie struktur jednostkowych

Możesz również definiować struktury, które nie mają żadnych pól! Są one nazywane
_strukturami jednostkowymi_, ponieważ zachowują się podobnie do `()`, typu jednostkowego,
o którym wspomnieliśmy w sekcji ["Typ krotka"][tuples]<!-- ignore -->. Struktury jednostkowe
mogą być przydatne, gdy musisz zaimplementować trait na jakimś typie, ale nie
masz żadnych danych, które chcesz przechować w samym typie. Omówimy traity
w Rozdziale 10. Oto przykład deklarowania i instancjonowania struktury jednostkowej
o nazwie `AlwaysEqual`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-04-unit-like-structs/src/main.rs}}
```

</Listing>

Aby zdefiniować `AlwaysEqual`, używamy słowa kluczowego `struct`, nazwy, którą chcemy, a
następnie średnika. Nie ma potrzeby nawiasów klamrowych ani nawiasów! Następnie możemy uzyskać
instancję `AlwaysEqual` w zmiennej `subject` w podobny sposób: używając
nazwy, którą zdefiniowaliśmy, bez żadnych nawiasów klamrowych ani nawiasów. Wyobraź sobie, że
później zaimplementujemy zachowanie dla tego typu takie, że każda instancja
`AlwaysEqual` jest zawsze równa każdej instancji dowolnego innego typu, być może aby
mieć znany wynik do celów testowych. Nie potrzebowalibyśmy żadnych danych, aby
zaimplementować to zachowanie! Zobaczysz w Rozdziale 10, jak definiować traity i
implementować je na dowolnym typie, w tym strukturach jednostkowych.

> ### Własność danych struktury
>
> W definicji struktury `User` w Listingu 5-1 użyliśmy posiadanego typu `String`
> zamiast typu wycinka łańcucha `&str`. To jest celowy wybór,
> ponieważ chcemy, aby każda instancja tej struktury posiadała wszystkie swoje dane i aby
> te dane były poprawne tak długo, jak długo cała struktura jest poprawna.
>
> Możliwe jest również, aby struktury przechowywały referencje do danych posiadanych przez coś
> innego, ale aby to zrobić, wymaga użycia _czasów życia_, funkcji Rusta, którą
> omówimy w Rozdziale 10. Czasy życia zapewniają, że dane, do których odnosi się struktura,
> są poprawne tak długo, jak długo struktura jest. Powiedzmy, że próbujesz przechować referencję
> w strukturze bez określania czasów życia, jak poniżej w
> *src/main.rs*; to nie zadziała:
>
> <Listing file-name="src/main.rs">
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore,does_not_compile
> struct User {
>     active: bool,
>     username: &str,
>     email: &str,
>     sign_in_count: u64,
> }
>
> fn main() {
>     let user1 = User {
>         active: true,
>         username: "someusername123",
>         email: "someone@example.com",
>         sign_in_count: 1,
>     };
> }
> ```
>
> </Listing>
>
> Kompilator będzie narzekał, że potrzebuje specyfikatorów czasu życia:
>
> ```console
> $ cargo run
>    Compiling structs v0.1.0 (file:///projects/structs)
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:3:15
>   |
> 3 |     username: &str,
>   |               ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 ~     username: &'a str,
>   |
>
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:4:12
>   |
> 4 |     email: &str,
>   |            ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 |     username: &str,
> 4 ~     email: &'a str,
>   |
>
> For more information about this error, try `rustc --explain E0106`.
> error: could not compile `structs` (bin "structs") due to 2 previous errors
> ```
>
> W Rozdziale 10 omówimy, jak naprawić te błędy, abyś mógł przechowywać
> referencje w strukturach, ale na razie naprawimy błędy takie jak te używając posiadanych
> typów, takich jak `String`, zamiast referencji, takich jak `&str`.

<!-- manual-regeneration
for the error above
after running update-rustc.sh:
pbcopy < listings/ch05-using-structs-to-structure-related-data/no-listing-02-reference-in-struct/output.txt
paste above
add `> ` before every line -->

[tuples]: ch03-02-data-types.html#the-tuple-type
[move]: ch04-01-what-is-ownership.html#variables-and-data-interacting-with-move
[copy]: ch04-01-what-is-ownership.html#stack-only-data-copy
