## Wszystkie miejsca, w których można używać wzorców

Wzorce pojawiają się w wielu miejscach w Ruście i używałeś ich dużo,
nie zdając sobie z tego sprawy! Ta sekcja omawia wszystkie miejsca, w których wzorce są
ważne.

### Ramiona `match`

Jak omówiono w Rozdziale 6, używamy wzorców w ramionach wyrażeń `match`.
Formalnie wyrażenia `match` są zdefiniowane jako słowo kluczowe `match`, wartość do
dopasowania oraz jedno lub więcej ramion match, które składają się ze wzorca i
wyrażenia do uruchomienia, jeśli wartość pasuje do wzorca tego ramienia, w ten sposób:

<pre><code>match <em>VALUE</em> {
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
}</code></pre>

Na przykład, oto wyrażenie `match` z Listingu 6-5, które dopasowuje do
wartości `Option<i32>` w zmiennej `x`:

```rust,ignore
match x {
    None => None,
    Some(i) => Some(i + 1),
}
```

Wzorce w tym wyrażeniu `match` to `None` i `Some(i)` po
lewej stronie każdej strzałki.

Jednym z wymagań dla wyrażeń `match` jest to, że muszą być wyczerpujące w
tym sensie, że wszystkie możliwości dla wartości w wyrażeniu `match` muszą
być uwzględnione. Jednym ze sposobów zapewnienia, że pokryłeś każdą możliwość, jest
posiadanie wzorca catch-all dla ostatniego ramienia: Na przykład nazwa zmiennej
pasująca do dowolnej wartości nigdy nie może zawieść i tym samym pokrywa każdy pozostały przypadek.

Szczególny wzorzec `_` będzie pasował do wszystkiego, ale nigdy nie wiąże się ze
zmienną, więc jest często używany w ostatnim ramieniu match. Wzorzec `_` może być
użyteczny, gdy chcesz zignorować dowolną wartość nieokreśloną, na przykład. Omówimy
wzorzec `_` bardziej szczegółowo w ["Ignorowanie wartości we
wzorcu"][ignoring-values-in-a-pattern]<!-- ignore --> później w tym rozdziale.

### Instrukcje `let`

Przed tym rozdziałem omówiliśmy tylko jawnie używanie wzorców z
`match` i `if let`, ale w rzeczywistości używaliśmy wzorców również w innych miejscach,
w tym w instrukcjach `let`. Na przykład rozważ to proste
przypisanie zmiennej z `let`:

```rust
let x = 5;
```

Za każdym razem, gdy używałeś instrukcji `let` w ten sposób, używałeś wzorców,
chociaż mogłeś sobie z tego nie zdawać sprawy! Bardziej formalnie instrukcja `let` wygląda
tak:

<pre>
<code>let <em>PATTERN</em> = <em>EXPRESSION</em>;</code>
</pre>

W instrukcjach takich jak `let x = 5;` z nazwą zmiennej w miejscu PATTERN, nazwa
zmiennej jest po prostu szczególnie prostą formą wzorca. Rust porównuje
wyrażenie ze wzorcem i przypisuje wszystkie nazwy, które znajdzie. Więc w
przykładzie `let x = 5;`, `x` jest wzorcem, który oznacza "zwiąż to, co tutaj pasuje, ze
zmienną `x`." Ponieważ nazwa `x` jest całym wzorcem, ten wzorzec
skutecznie oznacza "zwiąż wszystko ze zmienną `x`, niezależnie od wartości."

Aby zobaczyć aspekt dopasowywania wzorców `let` wyraźniej, rozważ Listing
19-1, który używa wzorca z `let` do destrukturyzacji krotki.

<Listing number="19-1" caption="Używanie wzorca do destrukturyzacji krotki i utworzenia trzech zmiennych naraz">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-01/src/main.rs:here}}
```

</Listing>

Tutaj dopasowujemy krotkę do wzorca. Rust porównuje wartość `(1, 2, 3)`
ze wzorcem `(x, y, z)` i widzi, że wartość pasuje do wzorca—to znaczy
widzi, że liczba elementów jest taka sama w obu—więc Rust wiąże `1` z
`x`, `2` z `y` i `3` z `z`. Możesz myśleć o tym wzorcu krotki jako zagnieżdżeniu
trzech indywidualnych wzorców zmiennych wewnątrz niego.

Jeśli liczba elementów we wzorcu nie pasuje do liczby elementów
w krotce, ogólny typ nie będzie pasował i otrzymamy błąd kompilatora. Na
przykład Listing 19-2 pokazuje próbę destrukturyzacji krotki z trzema
elementami do dwóch zmiennych, co nie zadziała.

<Listing number="19-2" caption="Niepoprawne konstruowanie wzorca, którego zmienne nie pasują do liczby elementów w krotce">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-02/src/main.rs:here}}
```

</Listing>

Próba skompilowania tego kodu skutkuje tym błędem typu:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-02/output.txt}}
```

Aby naprawić błąd, moglibyśmy zignorować jedną lub więcej wartości w krotce, używając
`_` lub `..`, jak zobaczysz w sekcji ["Ignorowanie wartości we
wzorcu"][ignoring-values-in-a-pattern]<!-- ignore -->. Jeśli problemem
jest to, że mamy zbyt wiele zmiennych we wzorcu, rozwiązaniem jest dopasowanie
typów przez usunięcie zmiennych, aby liczba zmiennych równała się
liczbie elementów w krotce.

### Warunkowe wyrażenia `if let`

W Rozdziale 6 omówiliśmy, jak używać wyrażeń `if let` głównie jako krótszego
sposobu na napisanie odpowiednika `match`, który pasuje tylko do jednego przypadku.
Opcjonalnie `if let` może mieć odpowiadające `else` zawierające kod do uruchomienia, jeśli
wzorzec w `if let` nie pasuje.

Listing 19-3 pokazuje, że możliwe jest również mieszanie i dopasowywanie wyrażeń `if let`, `else
if` i `else if let`. Daje nam to większą elastyczność niż
wyrażenie `match`, w którym możemy wyrazić tylko jedną wartość do porównania ze
wzorcami. Ponadto Rust nie wymaga, aby warunki w serii `if
let`, `else if` i `else if let` ramion odnosiły się do siebie nawzajem.

Kod w Listingu 19-3 określa, jaki kolor nadać twojemu tłu na podstawie
serii sprawdzeń dla kilku warunków. W tym przykładzie stworzyliśmy
zmienne z zakodowanymi wartościami, które prawdziwy program mógłby otrzymać z danych wejściowych
użytkownika.

<Listing number="19-3" file-name="src/main.rs" caption="Mieszanie `if let`, `else if`, `else if let` i `else`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-03/src/main.rs}}
```

</Listing>

Jeśli użytkownik określi ulubiony kolor, ten kolor jest używany jako tło.
Jeśli nie określono ulubionego koloru i dzisiaj jest wtorek, kolor tła to
zielony. W przeciwnym razie, jeśli użytkownik określi swój wiek jako ciąg znaków i możemy go sparsować
jako liczbę pomyślnie, kolor to fioletowy lub pomarańczowy w zależności od
wartości liczby. Jeśli żaden z tych warunków nie ma zastosowania, kolor tła
to niebieski.

Ta struktura warunkowa pozwala nam obsługiwać złożone wymagania. Z
zakodowanymi wartościami, które mamy tutaj, ten przykład wydrukuje `Using purple as the
background color`.

Możesz zobaczyć, że `if let` może również wprowadzać nowe zmienne, które przesłaniają istniejące
zmienne w ten sam sposób, w jaki mogą to robić ramiona `match`: Linia `if let Ok(age) = age`
wprowadza nową zmienną `age`, która zawiera wartość wewnątrz wariantu `Ok`,
przesłaniając istniejącą zmienną `age`. To oznacza, że musimy umieścić warunek `if age >
30` w tym bloku: Nie możemy połączyć tych dwóch warunków w `if
let Ok(age) = age && age > 30`. Nowy `age`, który chcemy porównać z 30, nie jest
ważny, dopóki nowy zakres nie zacznie się nawiasem klamrowym.

Wadą używania wyrażeń `if let` jest to, że kompilator nie sprawdza
wyczerpywalności, podczas gdy w przypadku wyrażeń `match` to robi. Gdybyśmy pominęli
ostatni blok `else` i dlatego pominęli obsługę niektórych przypadków, kompilator nie
ostrzegłby nas o możliwym błędzie logicznym.

### Warunkowe pętle `while let`

Podobnie w konstrukcji do `if let`, warunkowa pętla `while let` pozwala
pętli `while` działać tak długo, jak wzorzec nadal pasuje. W Listingu
19-4 pokazujemy pętlę `while let`, która czeka na komunikaty wysyłane między wątkami,
ale w tym przypadku sprawdza `Result` zamiast `Option`.

<Listing number="19-4" caption="Używanie pętli `while let` do drukowania wartości tak długo, jak `rx.recv()` zwraca `Ok`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-04/src/main.rs:here}}
```

</Listing>

Ten przykład drukuje `1`, `2`, a następnie `3`. Metoda `recv` pobiera pierwszy
komunikat ze strony odbiorczej kanału i zwraca `Ok(value)`. Gdy
po raz pierwszy zobaczyliśmy `recv` w Rozdziale 16, rozpakowaliśmy błąd bezpośrednio lub
wchodziliśmy w interakcję z nim jako iteratorem, używając pętli `for`. Jak pokazuje Listing 19-4,
możemy również użyć `while let`, ponieważ metoda `recv` zwraca `Ok`
za każdym razem, gdy przychodzi komunikat, dopóki nadawca istnieje, a następnie produkuje
`Err`, gdy strona nadawcza się rozłączy.

### Pętle `for`

W pętli `for` wartość, która bezpośrednio następuje po słowie kluczowym `for`, jest
wzorcem. Na przykład w `for x in y`, `x` jest wzorcem. Listing 19-5
demonstruje, jak użyć wzorca w pętli `for` do destrukturyzacji lub rozbicia
krotki jako części pętli `for`.

<Listing number="19-5" caption="Używanie wzorca w pętli `for` do destrukturyzacji krotki">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-05/src/main.rs:here}}
```

</Listing>

Kod w Listingu 19-5 wydrukuje następujące:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-05/output.txt}}
```

Adaptujemy iterator używając metody `enumerate`, aby produkował wartość
i indeks dla tej wartości, umieszczone w krotce. Pierwsza wyprodukowana wartość to
krotka `(0, 'a')`. Gdy ta wartość jest dopasowana do wzorca `(index,
value)`, index będzie `0`, a value będzie `'a'`, drukując pierwszą linię
wyjścia.

### Parametry funkcji

Parametry funkcji mogą również być wzorcami. Kod w Listingu 19-6, który
deklaruje funkcję o nazwie `foo`, która przyjmuje jeden parametr o nazwie `x` typu
`i32`, powinien już wyglądać znajomo.

<Listing number="19-6" caption="Sygnatura funkcji używająca wzorców w parametrach">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-06/src/main.rs:here}}
```

</Listing>

Część `x` jest wzorcem! Jak zrobiliśmy z `let`, moglibyśmy dopasować krotkę w
argumentach funkcji do wzorca. Listing 19-7 dzieli wartości w krotce,
gdy przekazujemy ją do funkcji.

<Listing number="19-7" file-name="src/main.rs" caption="Funkcja z parametrami, które destrukturyzują krotkę">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-07/src/main.rs}}
```

</Listing>

Ten kod drukuje `Current location: (3, 5)`. Wartości `&(3, 5)` pasują do
wzorca `&(x, y)`, więc `x` to wartość `3`, a `y` to wartość `5`.

Możemy również używać wzorców w listach parametrów domknięć w ten sam sposób, co w
listach parametrów funkcji, ponieważ domknięcia są podobne do funkcji, jak
omówiono w Rozdziale 13.

W tym momencie widziałeś kilka sposobów używania wzorców, ale wzorce nie
działają tak samo w każdym miejscu, w którym możemy ich używać. W niektórych miejscach wzorce muszą
być irrefutable; w innych okolicznościach mogą być refutable. Omówimy
te dwie koncepcje dalej.

[ignoring-values-in-a-pattern]: ch19-03-pattern-syntax.html#ignoring-values-in-a-pattern
