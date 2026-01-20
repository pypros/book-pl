## Funkcje

Funkcje są powszechne w kodzie Rusta. Widziałeś już jedną z najważniejszych
funkcji w języku: funkcję `main`, która jest punktem wejścia
wielu programów. Widziałeś również słowo kluczowe `fn`, które pozwala
deklarować nowe funkcje.

Kod Rusta używa _snake case_ jako konwencjonalnego stylu dla nazw funkcji i zmiennych,
w którym wszystkie litery są małe, a podkreślenia oddzielają słowa.
Oto program, który zawiera przykładową definicję funkcji:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-16-functions/src/main.rs}}
```

Definiujemy funkcję w Rust, wprowadzając `fn`, po którym następuje nazwa funkcji i
zestaw nawiasów. Nawiasy klamrowe mówią kompilatorowi, gdzie ciało funkcji
zaczyna się i kończy.

Możemy wywołać dowolną funkcję, którą zdefiniowaliśmy, wprowadzając jej nazwę, po której następuje zestaw
nawiasów. Ponieważ `another_function` jest zdefiniowana w programie, może być
wywołana z wewnątrz funkcji `main`. Zauważ, że zdefiniowaliśmy `another_function`
_po_ funkcji `main` w kodzie źródłowym; mogliśmy ją zdefiniować wcześniej
również. Rust nie dba o to, gdzie definiujesz swoje funkcje, tylko że są
zdefiniowane gdzieś w zakresie, który może być widziany przez wywołującego.

Zacznijmy nowy projekt binarny o nazwie _functions_, aby zbadać funkcje
dalej. Umieść przykład `another_function` w _src/main.rs_ i uruchom go. Powinieneś
zobaczyć następujący wynik:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-16-functions/output.txt}}
```

Linie wykonują się w kolejności, w jakiej pojawiają się w funkcji `main`.
Najpierw wypisuje się wiadomość "Hello, world!", a następnie `another_function` jest wywoływana
i jej wiadomość jest wypisywana.

### Parametry

Możemy definiować funkcje, aby miały _parametry_, które są specjalnymi zmiennymi, które
są częścią sygnatury funkcji. Gdy funkcja ma parametry, możesz
dostarczyć jej konkretne wartości dla tych parametrów. Technicznie konkretne
wartości nazywane są _argumentami_, ale w swobodnej rozmowie ludzie mają tendencję do używania
słów _parametr_ i _argument_ zamiennie dla zmiennych
w definicji funkcji lub konkretnych wartości przekazywanych podczas wywoływania
funkcji.

W tej wersji `another_function` dodajemy parametr:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/src/main.rs}}
```

Spróbuj uruchomić ten program; powinieneś otrzymać następujący wynik:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/output.txt}}
```

Deklaracja `another_function` ma jeden parametr o nazwie `x`. Typ
`x` jest określony jako `i32`. Gdy przekazujemy `5` do `another_function`,
macro `println!` umieszcza `5` tam, gdzie para nawiasów klamrowych zawierających `x` była
w łańcuchu formatującym.

W sygnaturach funkcji _musisz_ zadeklarować typ każdego parametru. To jest
celowa decyzja w projekcie Rusta: Wymaganie adnotacji typów w definicjach
funkcji oznacza, że kompilator prawie nigdy nie potrzebuje, abyś ich używał gdzie indziej w
kodzie, aby dowiedzieć się, jaki typ masz na myśli. Kompilator jest również w stanie dać
bardziej pomocne komunikaty błędów, jeśli wie, jakich typów funkcja oczekuje.

Podczas definiowania wielu parametrów oddziel deklaracje parametrów
przecinkami, tak jak to:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/src/main.rs}}
```

Ten przykład tworzy funkcję o nazwie `print_labeled_measurement` z dwoma
parametrami. Pierwszy parametr nazywa się `value` i jest `i32`. Drugi nazywa się
`unit_label` i jest typu `char`. Funkcja następnie wypisuje tekst zawierający
zarówno `value`, jak i `unit_label`.

Spróbujmy uruchomić ten kod. Zastąp program obecnie w pliku _src/main.rs_
projektu _functions_ poprzednim przykładem i uruchom go używając `cargo
run`:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/output.txt}}
```

Ponieważ wywołaliśmy funkcję z `5` jako wartością dla `value` i `'h'` jako
wartością dla `unit_label`, wynik programu zawiera te wartości.

### Instrukcje i wyrażenia

Ciała funkcji składają się z serii instrukcji opcjonalnie kończących się
wyrażeniem. Do tej pory funkcje, które omówiliśmy, nie zawierały kończącego
wyrażenia, ale widziałeś wyrażenie jako część instrukcji. Ponieważ
Rust jest językiem opartym na wyrażeniach, to jest ważne rozróżnienie do
zrozumienia. Inne języki nie mają tych samych rozróżnień, więc przyjrzyjmy się,
czym są instrukcje i wyrażenia oraz jak ich różnice wpływają na ciała
funkcji.

- _Instrukcje_ to polecenia, które wykonują jakąś akcję i nie zwracają
  wartości.
- _Wyrażenia_ ewaluują do wynikowej wartości.

Przyjrzyjmy się kilku przykładom.

Faktycznie już używaliśmy instrukcji i wyrażeń. Tworzenie zmiennej i
przypisywanie jej wartości za pomocą słowa kluczowego `let` jest instrukcją. W Listingu 3-1
`let y = 6;` jest instrukcją.

<Listing number="3-1" file-name="src/main.rs" caption="Deklaracja funkcji `main` zawierająca jedną instrukcję">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-01/src/main.rs}}
```

</Listing>

Definicje funkcji są również instrukcjami; cały poprzedni przykład jest
instrukcją sam w sobie. (Jak zobaczymy wkrótce, wywoływanie funkcji nie jest
instrukcją.)

Instrukcje nie zwracają wartości. Dlatego nie możesz przypisać instrukcji `let`
do innej zmiennej, jak próbuje zrobić następujący kod; otrzymasz błąd:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/src/main.rs}}
```

Gdy uruchomisz ten program, błąd, który otrzymasz, wygląda tak:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/output.txt}}
```

Instrukcja `let y = 6` nie zwraca wartości, więc nie ma niczego, z czym
`x` mogłoby się związać. To różni się od tego, co dzieje się w innych językach, takich jak
C i Ruby, gdzie przypisanie zwraca wartość przypisania. W tych
językach możesz napisać `x = y = 6` i mieć zarówno `x`, jak i `y` z wartością
`6`; to nie jest przypadek w Rust.

Wyrażenia ewaluują do wartości i stanowią większość reszty kodu, który
będziesz pisać w Rust. Rozważ operację matematyczną, taką jak `5 + 6`, która jest
wyrażeniem, które ewaluuje do wartości `11`. Wyrażenia mogą być częścią
instrukcji: W Listingu 3-1 `6` w instrukcji `let y = 6;` jest
wyrażeniem, które ewaluuje do wartości `6`. Wywoływanie funkcji jest
wyrażeniem. Wywoływanie macro jest wyrażeniem. Nowy blok zakresu stworzony za pomocą
nawiasów klamrowych jest wyrażeniem, na przykład:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-20-blocks-are-expressions/src/main.rs}}
```

To wyrażenie:

```rust,ignore
{
    let x = 3;
    x + 1
}
```

jest blokiem, który w tym przypadku ewaluuje do `4`. Ta wartość zostaje związana z `y`
jako część instrukcji `let`. Zauważ linię `x + 1` bez średnika na
końcu, co jest niepodobne do większości linii, które widziałeś do tej pory. Wyrażenia nie
zawierają kończących średników. Jeśli dodasz średnik na końcu
wyrażenia, przekształcisz je w instrukcję, i wtedy nie zwróci wartości.
Pamiętaj o tym, gdy będziesz eksplorować wartości zwracane funkcji i wyrażenia dalej.

### Funkcje z wartościami zwracanymi

Funkcje mogą zwracać wartości do kodu, który je wywołuje. Nie nazywamy wartości
zwracanych, ale musimy zadeklarować ich typ po strzałce (`->`). W Rust
wartość zwracana funkcji jest synonimem wartości końcowego
wyrażenia w bloku ciała funkcji. Możesz wcześnie wrócić z
funkcji, używając słowa kluczowego `return` i określając wartość, ale większość
funkcji zwraca ostatnie wyrażenie niejawnie. Oto przykład
funkcji, która zwraca wartość:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/src/main.rs}}
```

Nie ma wywołań funkcji, makr, ani nawet instrukcji `let` w funkcji `five`
—tylko liczba `5` sama w sobie. To jest całkowicie poprawna funkcja w
Rust. Zauważ, że typ zwracany funkcji jest również określony jako `-> i32`. Spróbuj
uruchomić ten kod; wynik powinien wyglądać tak:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/output.txt}}
```

`5` w `five` jest wartością zwracaną funkcji, dlatego typ zwracany
to `i32`. Zbadajmy to bardziej szczegółowo. Są dwa ważne fragmenty:
Po pierwsze, linia `let x = five();` pokazuje, że używamy wartości zwracanej
funkcji do zainicjalizowania zmiennej. Ponieważ funkcja `five` zwraca `5`,
ta linia jest taka sama jak następująca:

```rust
let x = 5;
```

Po drugie, funkcja `five` nie ma parametrów i definiuje typ
wartości zwracanej, ale ciało funkcji to samotne `5` bez średnika,
ponieważ jest to wyrażenie, którego wartość chcemy zwrócić.

Przyjrzyjmy się innemu przykładowi:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-22-function-parameter-and-return/src/main.rs}}
```

Uruchomienie tego kodu wypisze `The value of x is: 6`. Ale co się stanie, jeśli
umieścimy średnik na końcu linii zawierającej `x + 1`, zmieniając ją z
wyrażenia na instrukcję?

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/src/main.rs}}
```

Kompilacja tego kodu spowoduje błąd, jak następuje:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/output.txt}}
```

Główny komunikat błędu, `mismatched types`, ujawnia główny problem z tym
kodem. Definicja funkcji `plus_one` mówi, że zwróci
`i32`, ale instrukcje nie ewaluują do wartości, co jest wyrażone przez `()`,
typ unit. Dlatego nic nie jest zwracane, co jest sprzeczne z definicją
funkcji i skutkuje błędem. W tym wyniku Rust dostarcza komunikat, aby
ewentualnie pomóc naprawić ten problem: Sugeruje usunięcie średnika, co
naprawiłoby błąd.
