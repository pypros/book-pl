## Składnia Wzorców

W tej sekcji zbierzemy całą składnię, która jest prawidłowa we wzorcach i
omówimy, dlaczego i kiedy możesz chcieć użyć każdej z nich.

### Dopasowywanie Literałów

Jak widziałeś w Rozdziale 6, możesz dopasowywać wzorce bezpośrednio do
literałów. Poniższy kod podaje kilka przykładów:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-01-literals/src/main.rs:here}}
```

Ten kod wypisuje `one`, ponieważ wartość w `x` wynosi `1`. Ta składnia jest
przydatna, gdy chcesz, aby twój kod podjął działanie, jeśli otrzyma konkretną
wartość.

### Dopasowywanie Nazwanych Zmiennych

Nazwane zmienne to nieodrzucalne wzorce, które dopasowują dowolną wartość i
używaliśmy ich wiele razy w tej książce. Jednak istnieje komplikacja, gdy
używasz nazwanych zmiennych w wyrażeniach `match`, `if let` lub `while let`.
Ponieważ każdy z tych rodzajów wyrażeń rozpoczyna nowy zakres, zmienne
zadeklarowane jako część wzorca wewnątrz tych wyrażeń będą przesłaniać te o tej
samej nazwie poza konstrukcjami, tak jak ma to miejsce ze wszystkimi zmiennymi.
W Listingu 19-11 deklarujemy zmienną o nazwie `x` z wartością `Some(5)` i
zmienną `y` z wartością `10`. Następnie tworzymy wyrażenie `match` na wartości
`x`. Spójrz na wzorce w ramionach match i `println!` na końcu i spróbuj
zgadnąć, co kod wypisze przed uruchomieniem tego kodu lub czytaniem dalej.

<Listing number="19-11" file-name="src/main.rs" caption="Wyrażenie `match` z ramieniem, które wprowadza nową zmienną przesłaniającą istniejącą zmienną `y`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-11/src/main.rs:here}}
```

</Listing>

Przejdźmy przez to, co się dzieje, gdy wyrażenie `match` się wykonuje. Wzorzec
w pierwszym ramieniu match nie pasuje do zdefiniowanej wartości `x`, więc kod
kontynuuje.

Wzorzec w drugim ramieniu match wprowadza nową zmienną o nazwie `y`, która
będzie dopasowywać dowolną wartość wewnątrz wartości `Some`. Ponieważ jesteśmy
w nowym zakresie wewnątrz wyrażenia `match`, to jest nowa zmienna `y`, a nie
`y`, którą zadeklarowaliśmy na początku z wartością `10`. To nowe wiązanie `y`
będzie dopasowywać dowolną wartość wewnątrz `Some`, co mamy w `x`. Dlatego to
nowe `y` wiąże się z wewnętrzną wartością `Some` w `x`. Ta wartość to `5`, więc
wyrażenie dla tego ramienia się wykonuje i wypisuje `Matched, y = 5`.

Gdyby `x` było wartością `None` zamiast `Some(5)`, wzorce w pierwszych dwóch
ramionach nie pasowałyby, więc wartość pasowałaby do podkreślenia. Nie
wprowadziliśmy zmiennej `x` we wzorcu ramienia z podkreśleniem, więc `x` w
wyrażeniu to nadal zewnętrzne `x`, które nie zostało przesłonięte. W tym
hipotetycznym przypadku `match` wypisałoby `Default case, x = None`.

Gdy wyrażenie `match` się kończy, jego zakres się kończy, podobnie jak zakres
wewnętrznego `y`. Ostatnie `println!` produkuje `at the end: x = Some(5), y =
10`.

Aby utworzyć wyrażenie `match`, które porównuje wartości zewnętrznego `x` i `y`,
zamiast wprowadzać nową zmienną, która przesłania istniejącą zmienną `y`,
musielibyśmy użyć warunkowego strażnika match. Porozmawiamy o strażnikach match
później w sekcji ["Dodawanie Warunków za Pomocą Strażników
Match"](#adding-conditionals-with-match-guards)<!-- ignore -->.

<!-- Old headings. Do not remove or links may break. -->
<a id="multiple-patterns"></a>

### Dopasowywanie Wielu Wzorców

W wyrażeniach `match` możesz dopasowywać wiele wzorców używając składni `|`,
która jest operatorem wzorca _lub_. Na przykład w poniższym kodzie dopasowujemy
wartość `x` do ramion match, z których pierwsze ma opcję _lub_, co oznacza, że
jeśli wartość `x` pasuje do którejkolwiek z wartości w tym ramieniu, kod tego
ramienia się wykona:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-02-multiple-patterns/src/main.rs:here}}
```

Ten kod wypisuje `one or two`.

### Dopasowywanie Zakresów Wartości za Pomocą `..=`

Składnia `..=` pozwala nam dopasowywać do włącznego zakresu wartości. W
poniższym kodzie, gdy wzorzec pasuje do którejkolwiek z wartości w podanym
zakresie, to ramię się wykona:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-03-ranges/src/main.rs:here}}
```

Jeśli `x` wynosi `1`, `2`, `3`, `4` lub `5`, pierwsze ramię będzie pasować. Ta
składnia jest wygodniejsza dla wielu wartości dopasowania niż użycie operatora
`|` do wyrażenia tej samej idei; gdybyśmy mieli użyć `|`, musielibyśmy określić
`1 | 2 | 3 | 4 | 5`. Określenie zakresu jest znacznie krótsze, szczególnie
jeśli chcemy dopasować, powiedzmy, dowolną liczbę między 1 a 1000!

Kompilator sprawdza, czy zakres nie jest pusty w czasie kompilacji, a ponieważ
jedynymi typami, dla których Rust może stwierdzić, czy zakres jest pusty, czy
nie, są `char` i wartości numeryczne, zakresy są dozwolone tylko z wartościami
numerycznymi lub `char`.

Oto przykład używający zakresów wartości `char`:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-04-ranges-of-char/src/main.rs:here}}
```

Rust może stwierdzić, że `'c'` mieści się w zakresie pierwszego wzorca i
wypisuje `early ASCII letter`.

### Destrukturyzacja do Rozbicia Wartości

Możemy również używać wzorców do destrukturyzacji struktur, enumów i krotek, aby
użyć różnych części tych wartości. Przejdźmy przez każdą wartość.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs"></a>

#### Struktury

Listing 19-12 pokazuje strukturę `Point` z dwoma polami, `x` i `y`, które
możemy rozbić używając wzorca z instrukcją `let`.

<Listing number="19-12" file-name="src/main.rs" caption="Destrukturyzacja pól struktury do oddzielnych zmiennych">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-12/src/main.rs}}
```

</Listing>

Ten kod tworzy zmienne `a` i `b`, które pasują do wartości pól `x` i `y`
struktury `p`. Ten przykład pokazuje, że nazwy zmiennych we wzorcu nie muszą
pasować do nazw pól struktury. Jednak powszechne jest dopasowywanie nazw
zmiennych do nazw pól, aby łatwiej było zapamiętać, które zmienne pochodzą z
których pól. Ze względu na to powszechne użycie i ponieważ pisanie `let Point {
x: x, y: y } = p;` zawiera dużo duplikacji, Rust ma skrót dla wzorców, które
pasują do pól struktury: wystarczy wymienić nazwę pola struktury, a zmienne
utworzone ze wzorca będą miały te same nazwy. Listing 19-13 zachowuje się w ten
sam sposób co kod w Listingu 19-12, ale zmienne utworzone we wzorcu `let` to
`x` i `y` zamiast `a` i `b`.

<Listing number="19-13" file-name="src/main.rs" caption="Destrukturyzacja pól struktury używając skrótu pola struktury">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-13/src/main.rs}}
```

</Listing>

Ten kod tworzy zmienne `x` i `y`, które pasują do pól `x` i `y` zmiennej `p`.
Wynikiem jest to, że zmienne `x` i `y` zawierają wartości ze struktury `p`.

Możemy również destrukturyzować z wartościami literałowymi jako częścią wzorca
struktury, zamiast tworzyć zmienne dla wszystkich pól. Pozwala nam to testować
niektóre pola pod kątem konkretnych wartości, jednocześnie tworząc zmienne do
destrukturyzacji innych pól.

W Listingu 19-14 mamy wyrażenie `match`, które rozdziela wartości `Point` na
trzy przypadki: punkty, które leżą bezpośrednio na osi `x` (co jest prawdą, gdy
`y = 0`), na osi `y` (`x = 0`) lub na żadnej z osi.

<Listing number="19-14" file-name="src/main.rs" caption="Destrukturyzacja i dopasowywanie wartości literałowych w jednym wzorcu">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-14/src/main.rs:here}}
```

</Listing>

Pierwsze ramię będzie pasować do dowolnego punktu, który leży na osi `x`,
określając, że pole `y` pasuje, jeśli jego wartość pasuje do literału `0`.
Wzorzec nadal tworzy zmienną `x`, której możemy użyć w kodzie dla tego ramienia.

Podobnie drugie ramię pasuje do dowolnego punktu na osi `y`, określając, że pole
`x` pasuje, jeśli jego wartość wynosi `0` i tworzy zmienną `y` dla wartości pola
`y`. Trzecie ramię nie określa żadnych literałów, więc pasuje do dowolnego
innego `Point` i tworzy zmienne dla obu pól `x` i `y`.

W tym przykładzie wartość `p` pasuje do drugiego ramienia ze względu na to, że
`x` zawiera `0`, więc ten kod wypisze `On the y axis at 7`.

Pamiętaj, że wyrażenie `match` przestaje sprawdzać ramiona, gdy znajdzie
pierwszy pasujący wzorzec, więc nawet jeśli `Point { x: 0, y: 0 }` jest na osi
`x` i osi `y`, ten kod wypisałby tylko `On the x axis at 0`.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-enums"></a>

#### Enumy

Destrukturyzowaliśmy enumy w tej książce (na przykład Listing 6-5 w Rozdziale
6), ale jeszcze nie omówiliśmy jawnie, że wzorzec do destrukturyzacji enuma
odpowiada sposobowi, w jaki dane przechowywane w enumie są zdefiniowane. Jako
przykład, w Listingu 19-15 używamy enuma `Message` z Listingu 6-2 i piszemy
`match` ze wzorcami, które będą destrukturyzować każdą wewnętrzną wartość.

<Listing number="19-15" file-name="src/main.rs" caption="Destrukturyzacja wariantów enuma, które przechowują różne rodzaje wartości">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-15/src/main.rs}}
```

</Listing>

Ten kod wypisze `Change color to red 0, green 160, and blue 255`. Spróbuj
zmienić wartość `msg`, aby zobaczyć, jak działa kod z innych ramion.

Dla wariantów enuma bez żadnych danych, takich jak `Message::Quit`, nie możemy
destrukturyzować wartości dalej. Możemy tylko dopasować do literalnej wartości
`Message::Quit` i żadne zmienne nie są w tym wzorcu.

Dla wariantów enuma podobnych do struktur, takich jak `Message::Move`, możemy
użyć wzorca podobnego do wzorca, który określamy do dopasowania struktur. Po
nazwie wariantu umieszczamy nawiasy klamrowe, a następnie wymieniamy pola ze
zmiennymi, abyśmy mogli rozbić części do użycia w kodzie dla tego ramienia.
Tutaj używamy skróconej formy, jak zrobiliśmy w Listingu 19-13.

Dla wariantów enuma podobnych do krotek, takich jak `Message::Write`, który
przechowuje krotkę z jednym elementem, i `Message::ChangeColor`, który
przechowuje krotkę z trzema elementami, wzorzec jest podobny do wzorca, który
określamy do dopasowania krotek. Liczba zmiennych we wzorcu musi pasować do
liczby elementów w wariancie, który dopasowujemy.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-nested-structs-and-enums"></a>

#### Zagnieżdżone Struktury i Enumy

Do tej pory wszystkie nasze przykłady dopasowywały struktury lub enumy na
jednym poziomie głębokości, ale dopasowywanie może działać również na
zagnieżdżonych elementach! Na przykład możemy zrefaktoryzować kod w Listingu
19-15, aby obsługiwać kolory RGB i HSV w wiadomości `ChangeColor`, jak pokazano
w Listingu 19-16.

<Listing number="19-16" caption="Dopasowywanie zagnieżdżonych enumów">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-16/src/main.rs}}
```

</Listing>

Wzorzec pierwszego ramienia w wyrażeniu `match` pasuje do wariantu enuma
`Message::ChangeColor`, który zawiera wariant `Color::Rgb`; następnie wzorzec
wiąże się z trzema wewnętrznymi wartościami `i32`. Wzorzec drugiego ramienia
również pasuje do wariantu enuma `Message::ChangeColor`, ale wewnętrzny enum
pasuje do `Color::Hsv` zamiast tego. Możemy określić te złożone warunki w
jednym wyrażeniu `match`, nawet jeśli zaangażowane są dwa enumy.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs-and-tuples"></a>

#### Struktury i Krotki

Możemy mieszać, dopasowywać i zagnieżdżać wzorce destrukturyzacji w jeszcze
bardziej złożone sposoby. Poniższy przykład pokazuje skomplikowaną
destrukturyzację, w której zagnieżdżamy struktury i krotki wewnątrz krotki i
destrukturyzujemy wszystkie wartości prymitywne:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-05-destructuring-structs-and-tuples/src/main.rs:here}}
```

Ten kod pozwala nam rozbić złożone typy na ich części składowe, abyśmy mogli
używać wartości, którymi jesteśmy zainteresowani, oddzielnie.

Destrukturyzacja ze wzorcami to wygodny sposób na użycie części wartości,
takich jak wartość z każdego pola w strukturze, oddzielnie od siebie.

### Ignorowanie Wartości we Wzorcu

Widziałeś, że czasami przydatne jest ignorowanie wartości we wzorcu, na przykład
w ostatnim ramieniu `match`, aby uzyskać catch-all, który faktycznie nic nie
robi, ale uwzględnia wszystkie pozostałe możliwe wartości. Istnieje kilka
sposobów ignorowania całych wartości lub części wartości we wzorcu: użycie
wzorca `_` (który widziałeś), użycie wzorca `_` wewnątrz innego wzorca, użycie
nazwy zaczynającej się od podkreślenia lub użycie `..`, aby zignorować
pozostałe części wartości. Zbadajmy, jak i dlaczego używać każdego z tych
wzorców.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-entire-value-with-_"></a>

#### Całą Wartość za Pomocą `_`

Używaliśmy podkreślenia jako wzorca wieloznacznego, który będzie pasować do
dowolnej wartości, ale nie wiąże się z wartością. Jest to szczególnie przydatne
jako ostatnie ramię w wyrażeniu `match`, ale możemy również użyć go w dowolnym
wzorcu, w tym parametrach funkcji, jak pokazano w Listingu 19-17.

<Listing number="19-17" file-name="src/main.rs" caption="Użycie `_` w sygnaturze funkcji">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-17/src/main.rs}}
```

</Listing>

Ten kod całkowicie zignoruje wartość `3` przekazaną jako pierwszy argument i
wypisze `This code only uses the y parameter: 4`.

W większości przypadków, gdy nie potrzebujesz już konkretnego parametru funkcji,
zmieniłbyś sygnaturę tak, aby nie zawierała nieużywanego parametru. Ignorowanie
parametru funkcji może być szczególnie przydatne w przypadkach, gdy na przykład
implementujesz cechę, gdy potrzebujesz określonej sygnatury typu, ale ciało
funkcji w twojej implementacji nie potrzebuje jednego z parametrów. Unikasz
wtedy otrzymania ostrzeżenia kompilatora o nieużywanych parametrach funkcji, jak
byłoby, gdybyś użył nazwy zamiast tego.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-parts-of-a-value-with-a-nested-_"></a>

#### Części Wartości za Pomocą Zagnieżdżonego `_`

Możemy również użyć `_` wewnątrz innego wzorca, aby zignorować tylko część
wartości, na przykład gdy chcemy przetestować tylko część wartości, ale nie
mamy użytku dla innych części w odpowiednim kodzie, który chcemy uruchomić.
Listing 19-18 pokazuje kod odpowiedzialny za zarządzanie wartością ustawienia.
Wymagania biznesowe są takie, że użytkownik nie powinien mieć możliwości
nadpisania istniejącej personalizacji ustawienia, ale może wyczyścić ustawienie
i nadać mu wartość, jeśli jest obecnie nieustawione.

<Listing number="19-18" caption="Użycie podkreślenia we wzorcach, które pasują do wariantów `Some`, gdy nie musimy używać wartości wewnątrz `Some`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-18/src/main.rs:here}}
```

</Listing>

Ten kod wypisze `Can't overwrite an existing customized value`, a następnie
`setting is Some(5)`. W pierwszym ramieniu match nie musimy dopasowywać ani
używać wartości wewnątrz żadnego wariantu `Some`, ale musimy przetestować
przypadek, gdy `setting_value` i `new_setting_value` są wariantem `Some`. W tym
przypadku wypisujemy powód, dla którego nie zmieniamy `setting_value` i nie
zostaje zmienione.

We wszystkich innych przypadkach (jeśli `setting_value` lub `new_setting_value`
jest `None`) wyrażonych przez wzorzec `_` w drugim ramieniu, chcemy pozwolić
`new_setting_value` stać się `setting_value`.

Możemy również użyć podkreśleń w wielu miejscach w jednym wzorcu, aby
zignorować konkretne wartości. Listing 19-19 pokazuje przykład ignorowania
drugiej i czwartej wartości w krotce pięciu elementów.

<Listing number="19-19" caption="Ignorowanie wielu części krotki">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-19/src/main.rs:here}}
```

</Listing>

Ten kod wypisze `Some numbers: 2, 8, 32`, a wartości `4` i `16` zostaną
zignorowane.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-unused-variable-by-starting-its-name-with-_"></a>

#### Nieużywaną Zmienną Zaczynając Jej Nazwę od `_`

Jeśli utworzysz zmienną, ale nie użyjesz jej nigdzie, Rust zazwyczaj wyda
ostrzeżenie, ponieważ nieużywana zmienna może być błędem. Jednak czasami
przydatne jest, aby móc utworzyć zmienną, której jeszcze nie użyjesz, na
przykład gdy prototypujesz lub dopiero zaczynasz projekt. W tej sytuacji możesz
powiedzieć Rustowi, aby nie ostrzegał cię o nieużywanej zmiennej, zaczynając
nazwę zmiennej od podkreślenia. W Listingu 19-20 tworzymy dwie nieużywane
zmienne, ale gdy kompilujemy ten kod, powinniśmy otrzymać ostrzeżenie tylko o
jednej z nich.

<Listing number="19-20" file-name="src/main.rs" caption="Rozpoczynanie nazwy zmiennej od podkreślenia, aby uniknąć ostrzeżeń o nieużywanych zmiennych">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-20/src/main.rs}}
```

</Listing>

Tutaj otrzymujemy ostrzeżenie o nieużywaniu zmiennej `y`, ale nie otrzymujemy
ostrzeżenia o nieużywaniu `_x`.

Zauważ, że istnieje subtelna różnica między użyciem tylko `_` a użyciem nazwy
zaczynającej się od podkreślenia. Składnia `_x` nadal wiąże wartość ze zmienną,
podczas gdy `_` w ogóle się nie wiąże. Aby pokazać przypadek, w którym ta
różnica ma znaczenie, Listing 19-21 dostarczy nam błąd.

<Listing number="19-21" caption="Nieużywana zmienna zaczynająca się od podkreślenia nadal wiąże wartość, co może przejąć własność wartości.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-21/src/main.rs:here}}
```

</Listing>

Otrzymamy błąd, ponieważ wartość `s` nadal zostanie przeniesiona do `_s`, co
uniemożliwia nam ponowne użycie `s`. Jednak użycie samego podkreślenia nigdy
nie wiąże się z wartością. Listing 19-22 skompiluje się bez żadnych błędów,
ponieważ `s` nie zostaje przeniesione do `_`.

<Listing number="19-22" caption="Użycie podkreślenia nie wiąże wartości.">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-22/src/main.rs:here}}
```

</Listing>

Ten kod działa dobrze, ponieważ nigdy nie wiążemy `s` z niczym; nie jest
przeniesione.

<a id="ignoring-remaining-parts-of-a-value-with-"></a>

#### Pozostałe Części Wartości za Pomocą `..`

Z wartościami, które mają wiele części, możemy użyć składni `..`, aby użyć
konkretnych części i zignorować resztę, unikając potrzeby wymieniania
podkreśleń dla każdej ignorowanej wartości. Wzorzec `..` ignoruje wszelkie
części wartości, których nie dopasowaliśmy jawnie w reszcie wzorca. W Listingu
19-23 mamy strukturę `Point`, która przechowuje współrzędną w przestrzeni
trójwymiarowej. W wyrażeniu `match` chcemy operować tylko na współrzędnej `x` i
zignorować wartości w polach `y` i `z`.

<Listing number="19-23" caption="Ignorowanie wszystkich pól `Point` z wyjątkiem `x` za pomocą `..`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-23/src/main.rs:here}}
```

</Listing>

Wymieniamy wartość `x`, a następnie po prostu dołączamy wzorzec `..`. Jest to
szybsze niż konieczność wymieniania `y: _` i `z: _`, szczególnie gdy pracujemy z
strukturami, które mają wiele pól w sytuacjach, gdy tylko jedno lub dwa pola są
istotne.

Składnia `..` rozszerzy się do tylu wartości, ile potrzeba. Listing 19-24
pokazuje, jak użyć `..` z krotką.

<Listing number="19-24" file-name="src/main.rs" caption="Dopasowywanie tylko pierwszej i ostatniej wartości w krotce i ignorowanie wszystkich innych wartości">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-24/src/main.rs}}
```

</Listing>

W tym kodzie pierwsza i ostatnia wartość są dopasowane z `first` i `last`.
`..` dopasuje i zignoruje wszystko pośrodku.

Jednak użycie `..` musi być jednoznaczne. Jeśli nie jest jasne, które wartości
są przeznaczone do dopasowania, a które powinny być zignorowane, Rust da nam
błąd. Listing 19-25 pokazuje przykład użycia `..` w niejednoznaczny sposób,
więc się nie skompiluje.

<Listing number="19-25" file-name="src/main.rs" caption="Próba użycia `..` w niejednoznaczny sposób">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-25/src/main.rs}}
```

</Listing>

Gdy kompilujemy ten przykład, otrzymujemy ten błąd:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-25/output.txt}}
```

Niemożliwe jest dla Rusta określenie, ile wartości w krotce zignorować przed
dopasowaniem wartości z `second`, a następnie ile dalszych wartości zignorować
później. Ten kod mógłby oznaczać, że chcemy zignorować `2`, związać `second` z
`4`, a następnie zignorować `8`, `16` i `32`; lub że chcemy zignorować `2` i
`4`, związać `second` z `8`, a następnie zignorować `16` i `32`; i tak dalej.
Nazwa zmiennej `second` nie oznacza nic specjalnego dla Rusta, więc otrzymujemy
błąd kompilatora, ponieważ użycie `..` w dwóch miejscach w ten sposób jest
niejednoznaczne.

<!-- Old headings. Do not remove or links may break. -->

<a id="extra-conditionals-with-match-guards"></a>

### Dodawanie Warunków za Pomocą Strażników Match

_Strażnik match_ to dodatkowy warunek `if`, określony po wzorcu w ramieniu
`match`, który również musi pasować, aby to ramię zostało wybrane. Strażnicy
match są przydatni do wyrażania bardziej złożonych idei niż pozwala sam wzorzec.
Zauważ jednak, że są dostępne tylko w wyrażeniach `match`, a nie w wyrażeniach
`if let` lub `while let`.

Warunek może używać zmiennych utworzonych we wzorcu. Listing 19-26 pokazuje
`match`, gdzie pierwsze ramię ma wzorzec `Some(x)`, a także ma strażnika match
`if x % 2 == 0` (który będzie `true`, jeśli liczba jest parzysta).

<Listing number="19-26" caption="Dodawanie strażnika match do wzorca">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-26/src/main.rs:here}}
```

</Listing>

Ten przykład wypisze `The number 4 is even`. Gdy `num` jest porównywane do
wzorca w pierwszym ramieniu, pasuje, ponieważ `Some(4)` pasuje do `Some(x)`.
Następnie strażnik match sprawdza, czy reszta z dzielenia `x` przez 2 jest równa
0, a ponieważ jest, pierwsze ramię jest wybrane.

Gdyby `num` było `Some(5)` zamiast tego, strażnik match w pierwszym ramieniu
byłby `false`, ponieważ reszta z 5 podzielonego przez 2 wynosi 1, co nie jest
równe 0. Rust przeszedłby wtedy do drugiego ramienia, które by pasowało,
ponieważ drugie ramię nie ma strażnika match i dlatego pasuje do dowolnego
wariantu `Some`.

Nie ma sposobu, aby wyrazić warunek `if x % 2 == 0` wewnątrz wzorca, więc
strażnik match daje nam możliwość wyrażenia tej logiki. Wadą tej dodatkowej
ekspresyjności jest to, że kompilator nie próbuje sprawdzać wyczerpania, gdy
zaangażowane są wyrażenia strażnika match.

Omawiając Listing 19-11, wspomnieliśmy, że moglibyśmy użyć strażników match, aby
rozwiązać nasz problem przesłaniania wzorca. Przypomnij sobie, że utworzyliśmy
nową zmienną wewnątrz wzorca w wyrażeniu `match` zamiast używać zmiennej spoza
`match`. Ta nowa zmienna oznaczała, że nie mogliśmy testować względem wartości
zewnętrznej zmiennej. Listing 19-27 pokazuje, jak możemy użyć strażnika match,
aby naprawić ten problem.

<Listing number="19-27" file-name="src/main.rs" caption="Użycie strażnika match do testowania równości z zewnętrzną zmienną">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-27/src/main.rs}}
```

</Listing>

Ten kod teraz wypisze `Default case, x = Some(5)`. Wzorzec w drugim ramieniu
match nie wprowadza nowej zmiennej `y`, która przesłaniałaby zewnętrzne `y`, co
oznacza, że możemy użyć zewnętrznego `y` w strażniku match. Zamiast określać
wzorzec jako `Some(y)`, co przesłoniłoby zewnętrzne `y`, określamy `Some(n)`.
To tworzy nową zmienną `n`, która niczego nie przesłania, ponieważ nie ma
zmiennej `n` poza `match`.

Strażnik match `if n == y` nie jest wzorcem i dlatego nie wprowadza nowych
zmiennych. To `y` _jest_ zewnętrznym `y`, a nie nowym `y` przesłaniającym je, i
możemy szukać wartości, która ma taką samą wartość jak zewnętrzne `y`, porównując
`n` do `y`.

Możesz również użyć operatora _lub_ `|` w strażniku match, aby określić wiele
wzorców; warunek strażnika match będzie miał zastosowanie do wszystkich
wzorców. Listing 19-28 pokazuje pierwszeństwo przy łączeniu wzorca, który używa
`|` ze strażnikiem match. Ważną częścią tego przykładu jest to, że strażnik
match `if y` ma zastosowanie do `4`, `5` _i_ `6`, nawet jeśli może wyglądać, że
`if y` ma zastosowanie tylko do `6`.

<Listing number="19-28" caption="Łączenie wielu wzorców ze strażnikiem match">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-28/src/main.rs:here}}
```

</Listing>

Warunek match stwierdza, że ramię pasuje tylko wtedy, gdy wartość `x` jest równa
`4`, `5` lub `6` _i_ jeśli `y` jest `true`. Gdy ten kod się uruchamia, wzorzec
pierwszego ramienia pasuje, ponieważ `x` wynosi `4`, ale strażnik match `if y`
jest `false`, więc pierwsze ramię nie jest wybrane. Kod przechodzi do drugiego
ramienia, które pasuje, i ten program wypisuje `no`. Powodem jest to, że warunek
`if` ma zastosowanie do całego wzorca `4 | 5 | 6`, a nie tylko do ostatniej
wartości `6`. Innymi słowy, pierwszeństwo strażnika match w stosunku do wzorca
zachowuje się tak:

```text
(4 | 5 | 6) if y => ...
```

a nie tak:

```text
4 | 5 | (6 if y) => ...
```

Po uruchomieniu kodu zachowanie pierwszeństwa jest oczywiste: gdyby strażnik
match był zastosowany tylko do końcowej wartości na liście wartości określonych
za pomocą operatora `|`, ramię by pasowało i program wypisałby `yes`.

<!-- Old headings. Do not remove or links may break. -->

<a id="-bindings"></a>

### Użycie Wiązań `@`

Operator _at_ `@` pozwala nam utworzyć zmienną, która przechowuje wartość w tym
samym czasie, gdy testujemy tę wartość pod kątem dopasowania wzorca. W Listingu
19-29 chcemy przetestować, czy pole `id` `Message::Hello` mieści się w zakresie
`3..=7`. Chcemy również związać wartość ze zmienną `id`, abyśmy mogli jej użyć
w kodzie powiązanym z ramieniem.

<Listing number="19-29" caption="Użycie `@` do związania wartości we wzorcu podczas jej testowania">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-29/src/main.rs:here}}
```

</Listing>

Ten przykład wypisze `Found an id in range: 5`. Określając `id @` przed
zakresem `3..=7`, przechwytujemy jakąkolwiek wartość, która pasowała do zakresu,
w zmiennej o nazwie `id`, jednocześnie testując, że wartość pasowała do wzorca
zakresu.

W drugim ramieniu, gdzie mamy tylko zakres określony we wzorcu, kod powiązany z
ramieniem nie ma zmiennej, która zawiera rzeczywistą wartość pola `id`. Wartość
pola `id` mogła być 10, 11 lub 12, ale kod, który idzie z tym wzorcem, nie wie,
która to jest. Kod wzorca nie jest w stanie użyć wartości z pola `id`, ponieważ
nie zapisaliśmy wartości `id` w zmiennej.

W ostatnim ramieniu, gdzie określiliśmy zmienną bez zakresu, mamy wartość
dostępną do użycia w kodzie ramienia w zmiennej o nazwie `id`. Powodem jest to,
że użyliśmy składni skrótu pola struktury. Ale nie zastosowaliśmy żadnego testu
do wartości w polu `id` w tym ramieniu, jak zrobiliśmy z pierwszymi dwoma
ramionami: dowolna wartość pasowałaby do tego wzorca.

Użycie `@` pozwala nam testować wartość i zapisać ją w zmiennej w jednym
wzorcu.

## Podsumowanie

Wzorce Rusta są bardzo przydatne w rozróżnianiu między różnymi rodzajami danych.
Gdy są używane w wyrażeniach `match`, Rust zapewnia, że twoje wzorce obejmują
każdą możliwą wartość, lub twój program się nie skompiluje. Wzorce w instrukcjach
`let` i parametrach funkcji czynią te konstrukcje bardziej użytecznymi,
umożliwiając destrukturyzację wartości na mniejsze części i przypisywanie tych
części do zmiennych. Możemy tworzyć proste lub złożone wzorce, aby zaspokoić
nasze potrzeby.

Następnie, w przedostatnim rozdziale książki, przyjrzymy się niektórym
zaawansowanym aspektom różnych funkcji Rusta.
