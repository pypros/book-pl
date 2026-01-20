## Typ wycinek

_Wycinki_ pozwalają ci odwoływać się do ciągłej sekwencji elementów w
[kolekcji](ch08-00-common-collections.md)<!-- ignore -->. Wycinek jest rodzajem
referencji, więc nie ma własności.

Oto mały problem programistyczny: Napisz funkcję, która przyjmuje łańcuch
słów oddzielonych spacjami i zwraca pierwsze słowo, które znajdzie w tym łańcuchu.
Jeśli funkcja nie znajdzie spacji w łańcuchu, cały łańcuch musi być
jednym słowem, więc cały łańcuch powinien zostać zwrócony.

> Uwaga: Dla celów wprowadzenia wycinków zakładamy tylko ASCII w
> tej sekcji; bardziej dokładna dyskusja o obsłudze UTF-8 jest w sekcji
> ["Przechowywanie tekstu zakodowanego w UTF-8 za pomocą łańcuchów"][strings]<!-- ignore -->
> Rozdziału 8.

Przeanalizujmy, jak napisalibyśmy sygnaturę tej funkcji bez używania
wycinków, aby zrozumieć problem, który wycinki rozwiążą:

```rust,ignore
fn first_word(s: &String) -> ?
```

Funkcja `first_word` ma parametr typu `&String`. Nie potrzebujemy
własności, więc to jest w porządku. (W idiomatycznym Rust funkcje nie przejmują własności
swoich argumentów, chyba że muszą, a powody tego staną się
jasne, gdy będziemy kontynuować.) Ale co powinniśmy zwrócić? Nie mamy naprawdę sposobu,
aby mówić o *części* łańcucha. Jednak moglibyśmy zwrócić indeks końca
słowa, wskazany przez spację. Spróbujmy tego, jak pokazano w Listingu 4-7.

<Listing number="4-7" file-name="src/main.rs" caption="Funkcja `first_word`, która zwraca wartość indeksu bajtu do parametru `String`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:here}}
```

</Listing>

Ponieważ musimy przejść przez `String` element po elemencie i sprawdzić, czy
wartość jest spacją, przekonwertujemy nasz `String` na tablicę bajtów używając
metody `as_bytes`.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:as_bytes}}
```

Następnie tworzymy iterator po tablicy bajtów używając metody `iter`:

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:iter}}
```

Omówimy iteratory bardziej szczegółowo w [Rozdziale 13][ch13]<!-- ignore -->.
Na razie wiedz, że `iter` jest metodą, która zwraca każdy element w kolekcji,
a `enumerate` opakowuje wynik `iter` i zwraca każdy element jako
część krotki zamiast tego. Pierwszy element krotki zwróconej z
`enumerate` jest indeksem, a drugi element jest referencją do elementu.
To jest trochę wygodniejsze niż obliczanie indeksu samodzielnie.

Ponieważ metoda `enumerate` zwraca krotkę, możemy użyć wzorców do
destrukturyzacji tej krotki. Będziemy omawiać wzorce więcej w [Rozdziale
6][ch6]<!-- ignore -->. W pętli `for` określamy wzorzec, który ma `i`
dla indeksu w krotce i `&item` dla pojedynczego bajtu w krotce.
Ponieważ otrzymujemy referencję do elementu z `.iter().enumerate()`, używamy
`&` we wzorcu.

Wewnątrz pętli `for` szukamy bajtu, który reprezentuje spację, używając
składni literału bajtowego. Jeśli znajdziemy spację, zwracamy pozycję.
W przeciwnym razie zwracamy długość łańcucha używając `s.len()`.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:inside_for}}
```

Mamy teraz sposób, aby dowiedzieć się indeksu końca pierwszego słowa w
łańcuchu, ale jest problem. Zwracamy `usize` samodzielnie, ale to jest
tylko znacząca liczba w kontekście `&String`. Innymi słowy,
ponieważ jest to oddzielna wartość od `String`, nie ma gwarancji, że
będzie nadal poprawna w przyszłości. Rozważ program w Listingu 4-8, który
używa funkcji `first_word` z Listingu 4-7.

<Listing number="4-8" file-name="src/main.rs" caption="Przechowywanie wyniku z wywołania funkcji `first_word`, a następnie zmiana zawartości `String`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-08/src/main.rs:here}}
```

</Listing>

Ten program kompiluje się bez żadnych błędów i również by to zrobił, gdybyśmy użyli `word`
po wywołaniu `s.clear()`. Ponieważ `word` nie jest połączone ze stanem `s`
w ogóle, `word` nadal zawiera wartość `5`. Moglibyśmy użyć tej wartości `5` z
zmienną `s`, aby spróbować wyodrębnić pierwsze słowo, ale byłby to błąd,
ponieważ zawartość `s` zmieniła się od czasu, gdy zapisaliśmy `5` w `word`.

Martwienie się o indeks w `word` wychodzący z synchronizacji z danymi w
`s` jest żmudne i podatne na błędy! Zarządzanie tymi indeksami jest jeszcze bardziej kruche, jeśli
napiszemy funkcję `second_word`. Jej sygnatura musiałaby wyglądać tak:

```rust,ignore
fn second_word(s: &String) -> (usize, usize) {
```

Teraz śledzimy początkowy _i_ końcowy indeks, i mamy jeszcze więcej
wartości, które zostały obliczone z danych w określonym stanie, ale nie są powiązane z
tym stanem w ogóle. Mamy trzy niepowiązane zmienne unoszące się wokół, które muszą
być utrzymywane w synchronizacji.

Na szczęście Rust ma rozwiązanie tego problemu: wycinki łańcuchów.

### Wycinki łańcuchów

_Wycinek łańcucha_ jest referencją do ciągłej sekwencji elementów
`String` i wygląda tak:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-17-slice/src/main.rs:here}}
```

Zamiast referencji do całego `String`, `hello` jest referencją do
części `String`, określonej w dodatkowym bicie `[0..5]`. Tworzymy wycinki
używając zakresu w nawiasach kwadratowych przez określenie
`[starting_index..ending_index]`, gdzie _`starting_index`_ jest pierwszą
pozycją w wycinku, a _`ending_index`_ jest o jeden więcej niż ostatnia pozycja
w wycinku. Wewnętrznie struktura danych wycinka przechowuje pozycję początkową
i długość wycinka, która odpowiada _`ending_index`_ minus
_`starting_index`_. Więc w przypadku `let world = &s[6..11];`, `world` byłby
wycinkiem, który zawiera wskaźnik do bajtu na indeksie 6 `s` z wartością długości
`5`.

Rysunek 4-7 pokazuje to na diagramie.

<img alt="Trzy tabele: tabela reprezentująca dane stosu s, która wskazuje
na bajt na indeksie 0 w tabeli danych łańcucha &quot;hello world&quot; na
stercie. Trzecia tabela reprezentuje dane stosu wycinka world, który
ma wartość długości 5 i wskazuje na bajt 6 tabeli danych sterty."
src="img/trpl04-07.svg" class="center" style="width: 50%;" />

<span class="caption">Rysunek 4-7: Wycinek łańcucha odnoszący się do części
`String`</span>

Ze składnią zakresu `..` Rusta, jeśli chcesz zacząć od indeksu 0, możesz pominąć
wartość przed dwiema kropkami. Innymi słowy, są one równe:

```rust
let s = String::from("hello");

let slice = &s[0..2];
let slice = &s[..2];
```

Podobnie, jeśli twój wycinek zawiera ostatni bajt `String`, możesz
pominąć końcową liczbę. To oznacza, że są one równe:

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[3..len];
let slice = &s[3..];
```

Możesz również pominąć obie wartości, aby wziąć wycinek całego łańcucha. Więc są
równe:

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[0..len];
let slice = &s[..];
```

> Uwaga: Indeksy zakresu wycinka łańcucha muszą występować na poprawnych granicach
> znaków UTF-8. Jeśli spróbujesz stworzyć wycinek łańcucha w środku
> znaku wielobajtowego, twój program zakończy się błędem.

Mając wszystkie te informacje na uwadze, przepiszmy `first_word`, aby zwracała
wycinek. Typ, który oznacza "wycinek łańcucha", jest zapisywany jako `&str`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-18-first-word-slice/src/main.rs:here}}
```

</Listing>

Otrzymujemy indeks końca słowa w ten sam sposób, co w Listingu 4-7, przez
szukanie pierwszego wystąpienia spacji. Gdy znajdziemy spację, zwracamy
wycinek łańcucha używając początku łańcucha i indeksu spacji jako
indeksów początkowego i końcowego.

Teraz, gdy wywołujemy `first_word`, otrzymujemy z powrotem pojedynczą wartość, która jest powiązana z
podstawowymi danymi. Wartość składa się z referencji do punktu początkowego
wycinka i liczby elementów w wycinku.

Zwracanie wycinka działałoby również dla funkcji `second_word`:

```rust,ignore
fn second_word(s: &String) -> &str {
```

Mamy teraz proste API, które jest znacznie trudniejsze do zepsucia, ponieważ
kompilator zapewni, że referencje do `String` pozostaną poprawne.
Pamiętasz błąd w programie w Listingu 4-8, gdy otrzymaliśmy indeks do
końca pierwszego słowa, ale potem wyczyściliśmy łańcuch, więc nasz indeks był niepoprawny?
Ten kod był logicznie niepoprawny, ale nie pokazywał żadnych natychmiastowych błędów.
Problemy pojawiłyby się później, gdybyśmy dalej próbowali używać indeksu pierwszego słowa z
opróżnionym łańcuchem. Wycinki sprawiają, że ten błąd jest niemożliwy i dają nam znać znacznie wcześniej,
że mamy problem z naszym kodem. Używanie wersji wycinkowej `first_word`
wyrzuci błąd czasu kompilacji:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/src/main.rs:here}}
```

</Listing>

Oto błąd kompilatora:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/output.txt}}
```

Przypomnij sobie z zasad wypożyczania, że jeśli mamy niemutowalną referencję do
czegoś, nie możemy również wziąć mutowalnej referencji. Ponieważ `clear` musi
obciąć `String`, musi otrzymać mutowalną referencję. `println!`
po wywołaniu `clear` używa referencji w `word`, więc niemutowalna
referencja musi nadal być aktywna w tym punkcie. Rust nie pozwala na mutowalną
referencję w `clear` i niemutowalną referencję w `word` na istnienie w tym
samym czasie, i kompilacja się nie powiedzie. Rust nie tylko uczynił nasze API łatwiejszym w użyciu,
ale również wyeliminował całą klasę błędów w czasie kompilacji!

<!-- Old headings. Do not remove or links may break. -->

<a id="string-literals-are-slices"></a>

#### Literały łańcuchowe jako wycinki

Przypomnij sobie, że rozmawialiśmy o literałach łańcuchowych przechowywanych wewnątrz pliku binarnego. Teraz,
gdy wiemy o wycinkach, możemy właściwie zrozumieć literały łańcuchowe:

```rust
let s = "Hello, world!";
```

Typ `s` tutaj to `&str`: To jest wycinek wskazujący na ten konkretny punkt
pliku binarnego. To jest również powód, dla którego literały łańcuchowe są niemutowalne; `&str` jest
niemutowalną referencją.

#### Wycinki łańcuchów jako parametry

Wiedza, że możesz brać wycinki literałów i wartości `String`, prowadzi nas do
jeszcze jednego ulepszenia `first_word`, a to jest jej sygnatura:

```rust,ignore
fn first_word(s: &String) -> &str {
```

Bardziej doświadczony Rustowiec napisałby sygnaturę pokazaną w Listingu 4-9
zamiast tego, ponieważ pozwala nam używać tej samej funkcji zarówno na wartościach `&String`,
jak i wartościach `&str`.

<Listing number="4-9" caption="Ulepszanie funkcji `first_word` przez użycie wycinka łańcucha dla typu parametru `s`">

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:here}}
```

</Listing>

Jeśli mamy wycinek łańcucha, możemy przekazać go bezpośrednio. Jeśli mamy `String`, możemy
przekazać wycinek `String` lub referencję do `String`. Ta
elastyczność wykorzystuje koercje deref, funkcję, którą omówimy w
sekcji ["Używanie koercji Deref w funkcjach i metodach"][deref-coercions]<!--
ignore --> Rozdziału 15.

Definiowanie funkcji, która przyjmuje wycinek łańcucha zamiast referencji do `String`,
sprawia, że nasze API jest bardziej ogólne i użyteczne bez utraty jakiejkolwiek funkcjonalności:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:usage}}
```

</Listing>

### Inne wycinki

Wycinki łańcuchów, jak możesz sobie wyobrazić, są specyficzne dla łańcuchów. Ale jest też
bardziej ogólny typ wycinka. Rozważ tę tablicę:

```rust
let a = [1, 2, 3, 4, 5];
```

Tak jak możemy chcieć odwołać się do części łańcucha, możemy chcieć odwołać się do
części tablicy. Zrobilibyśmy to tak:

```rust
let a = [1, 2, 3, 4, 5];

let slice = &a[1..3];

assert_eq!(slice, &[2, 3]);
```

Ten wycinek ma typ `&[i32]`. Działa w ten sam sposób, co wycinki łańcuchów, przez
przechowywanie referencji do pierwszego elementu i długości. Użyjesz tego rodzaju
wycinka dla wszystkich innych kolekcji. Omówimy te kolekcje
szczegółowo, gdy będziemy rozmawiać o wektorach w Rozdziale 8.

## Podsumowanie

Koncepcje własności, wypożyczania i wycinków zapewniają bezpieczeństwo pamięci w programach
Rust w czasie kompilacji. Język Rust daje ci kontrolę nad użyciem pamięci
w taki sam sposób jak inne języki programowania systemowego. Ale posiadanie
właściciela danych automatycznie czyszczącego te dane, gdy właściciel wychodzi poza zakres,
oznacza, że nie musisz pisać i debugować dodatkowego kodu, aby uzyskać tę kontrolę.

Własność wpływa na to, jak wiele innych części Rusta działa, więc będziemy rozmawiać o
tych koncepcjach dalej w całej reszcie książki. Przejdźmy do
Rozdziału 5 i przyjrzyjmy się grupowaniu fragmentów danych razem w `struct`.

[ch13]: ch13-02-iterators.html
[ch6]: ch06-02-match.html#patterns-that-bind-to-values
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[deref-coercions]: ch15-02-deref.html#using-deref-coercions-in-functions-and-methods
