## Uruchamianie kodu przy czyszczeniu za pomocą cechy `Drop`

Druga cecha ważna dla wzorca inteligentnego wskaźnika to `Drop`, która pozwala
dostosować, co się dzieje, gdy wartość ma wyjść poza zakres. Możesz
dostarczyć implementację cechy `Drop` dla dowolnego typu, a ten kod może
być użyty do zwolnienia zasobów, takich jak pliki lub połączenia sieciowe.

Wprowadzamy `Drop` w kontekście inteligentnych wskaźników, ponieważ
funkcjonalność cechy `Drop` jest prawie zawsze używana podczas implementacji
inteligentnego wskaźnika. Na przykład, gdy `Box<T>` jest upuszczany, zdealokuje
miejsce na stercie, na które wskazuje box.

W niektórych językach, dla niektórych typów, programista musi wywołać kod, aby zwolnić pamięć
lub zasoby za każdym razem, gdy kończy używać instancji tych typów. Przykłady
obejmują uchwyty plików, gniazda i blokady. Jeśli programista zapomni, system
może stać się przeciążony i zawiesić się. W Rust możesz określić, że określony
fragment kodu ma być uruchamiany za każdym razem, gdy wartość wychodzi poza zakres, a kompilator
wstawi ten kod automatycznie. W rezultacie nie musisz być ostrożny co do
umieszczania kodu czyszczącego wszędzie w programie, gdzie instancja określonego
typu jest zakończona—nadal nie będziesz wyciekać zasobów!

Określasz kod do uruchomienia, gdy wartość wychodzi poza zakres, implementując
cechę `Drop`. Cecha `Drop` wymaga zaimplementowania jednej metody o nazwie
`drop`, która przyjmuje mutowalną referencję do `self`. Aby zobaczyć, kiedy Rust wywołuje `drop`,
zaimplementujmy `drop` z instrukcjami `println!` na razie.

Listing 15-14 pokazuje strukturę `CustomSmartPointer`, której jedyną niestandardową
funkcjonalnością jest to, że wydrukuje `Dropping CustomSmartPointer!`, gdy
instancja wyjdzie poza zakres, aby pokazać, kiedy Rust uruchamia metodę `drop`.

<Listing number="15-14" file-name="src/main.rs" caption="Struktura `CustomSmartPointer`, która implementuje cechę `Drop`, gdzie umieścilibyśmy nasz kod czyszczący">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-14/src/main.rs}}
```

</Listing>

Cecha `Drop` jest zawarta w preludium, więc nie musimy jej wprowadzać do
zakresu. Implementujemy cechę `Drop` na `CustomSmartPointer` i dostarczamy
implementację metody `drop`, która wywołuje `println!`. Ciało metody
`drop` to miejsce, w którym umieściłbyś dowolną logikę, którą chciałbyś uruchomić, gdy
instancja twojego typu wychodzi poza zakres. Drukujemy tutaj trochę tekstu, aby
zademonstrować wizualnie, kiedy Rust wywoła `drop`.

W `main` tworzymy dwie instancje `CustomSmartPointer`, a następnie drukujemy
`CustomSmartPointers created`. Na końcu `main` nasze instancje
`CustomSmartPointer` wyjdą poza zakres, a Rust wywoła kod, który umieściliśmy
w metodzie `drop`, drukując naszą końcową wiadomość. Zauważ, że nie musieliśmy
wywołać metody `drop` jawnie.

Gdy uruchomimy ten program, zobaczymy następujące wyjście:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-14/output.txt}}
```

Rust automatycznie wywołał `drop` dla nas, gdy nasze instancje wyszły poza zakres,
wywołując kod, który określiliśmy. Zmienne są upuszczane w odwrotnej kolejności
ich utworzenia, więc `d` został upuszczony przed `c`. Celem tego przykładu jest
dać ci wizualny przewodnik, jak działa metoda `drop`; zazwyczaj określiłbyś
kod czyszczący, który twój typ musi uruchomić, zamiast komunikatu drukowania.

<!-- Old headings. Do not remove or links may break. -->

<a id="dropping-a-value-early-with-std-mem-drop"></a>

Niestety, nie jest proste wyłączenie automatycznej funkcjonalności `drop`.
Wyłączanie `drop` zazwyczaj nie jest konieczne; cały sens cechy
`Drop` polega na tym, że jest obsługiwana automatycznie. Czasami jednak
możesz chcieć wyczyścić wartość wcześnie. Jednym przykładem jest używanie inteligentnych
wskaźników, które zarządzają blokadami: Możesz chcieć wymusić metodę `drop`, która
zwalnia blokadę, aby inny kod w tym samym zakresie mógł uzyskać blokadę.
Rust nie pozwala ci wywołać metody `drop` cechy `Drop` ręcznie; zamiast tego
musisz wywołać funkcję `std::mem::drop` dostarczoną przez bibliotekę standardową,
jeśli chcesz wymusić upuszczenie wartości przed końcem jej zakresu.

Próba wywołania metody `drop` cechy `Drop` ręcznie przez modyfikację
funkcji `main` z Listingu 15-14 nie zadziała, jak pokazano w Listingu 15-15.

<Listing number="15-15" file-name="src/main.rs" caption="Próba wywołania metody `drop` z cechy `Drop` ręcznie, aby wyczyścić wcześnie">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-15/src/main.rs:here}}
```

</Listing>

Gdy spróbujemy skompilować ten kod, otrzymamy ten błąd:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-15/output.txt}}
```

Ten komunikat o błędzie stwierdza, że nie możemy jawnie wywołać `drop`. Komunikat
o błędzie używa terminu _destruktor_, który jest ogólnym terminem programistycznym
dla funkcji, która czyści instancję. _Destruktor_ jest analogiczny do
_konstruktora_, który tworzy instancję. Funkcja `drop` w Rust to jeden
konkretny destruktor.

Rust nie pozwala nam wywołać `drop` jawnie, ponieważ Rust nadal
automatycznie wywoła `drop` na wartości na końcu `main`. To spowodowałoby
błąd podwójnego zwolnienia, ponieważ Rust próbowałby wyczyścić tę samą wartość dwa razy.

Nie możemy wyłączyć automatycznego wstawiania `drop`, gdy wartość wychodzi poza
zakres, i nie możemy wywołać metody `drop` jawnie. Więc jeśli musimy wymusić
wyczyszczenie wartości wcześnie, używamy funkcji `std::mem::drop`.

Funkcja `std::mem::drop` różni się od metody `drop` w cesze `Drop`.
Wywołujemy ją, przekazując jako argument wartość, którą chcemy wymusić upuszczenie.
Funkcja jest w preludium, więc możemy zmodyfikować `main` w Listingu 15-15, aby
wywołać funkcję `drop`, jak pokazano w Listingu 15-16.

<Listing number="15-16" file-name="src/main.rs" caption="Wywoływanie `std::mem::drop`, aby jawnie upuścić wartość, zanim wyjdzie poza zakres">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-16/src/main.rs:here}}
```

</Listing>

Uruchomienie tego kodu wydrukuje następujące:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-16/output.txt}}
```

Tekst ``Dropping CustomSmartPointer with data `some data`!`` jest drukowany
między tekstem `CustomSmartPointer created` a `CustomSmartPointer dropped before
the end of main`, pokazując, że kod metody `drop` jest wywoływany, aby upuścić
`c` w tym momencie.

Możesz użyć kodu określonego w implementacji cechy `Drop` na wiele sposobów, aby
uczynić czyszczenie wygodnym i bezpiecznym: Na przykład możesz go użyć do utworzenia własnego
alokatora pamięci! Dzięki cechy `Drop` i systemowi własności Rusta nie
musisz pamiętać o czyszczeniu, ponieważ Rust robi to automatycznie.

Nie musisz się również martwić o problemy wynikające z przypadkowego
czyszczenia wartości nadal używanych: System własności, który zapewnia,
że referencje są zawsze prawidłowe, również zapewnia, że `drop` jest wywoływany tylko raz, gdy
wartość nie jest już używana.

Teraz, gdy zbadaliśmy `Box<T>` i niektóre cechy inteligentnych
wskaźników, przyjrzyjmy się kilku innym inteligentnym wskaźnikom zdefiniowanym w bibliotece
standardowej.
