## Czy `panic!`, czy nie `panic!`

Jak więc zdecydować, kiedy powinieneś wywołać `panic!`, a kiedy powinieneś zwrócić
`Result`? Gdy kod panikuje, nie ma sposobu na odzyskanie. Możesz wywołać `panic!`
dla każdej sytuacji błędu, niezależnie od tego, czy jest możliwy sposób odzyskania, czy nie, ale
wtedy podejmujesz decyzję, że sytuacja jest nieodwracalna w imieniu
kodu wywołującego. Gdy wybierasz zwrócenie wartości `Result`, dajesz
kodowi wywołującemu opcje. Kod wywołujący może wybrać próbę odzyskania w
sposób odpowiedni dla jego sytuacji lub może zdecydować, że wartość `Err`
w tym przypadku jest nieodwracalna, więc może wywołać `panic!` i zamienić twój
błąd odwracalny w nieodwracalny. Dlatego zwracanie `Result` jest
dobrym domyślnym wyborem, gdy definiujesz funkcję, która może zawieść.

W sytuacjach takich jak przykłady, kod prototypowy i testy bardziej
odpowiednie jest pisanie kodu, który panikuje, zamiast zwracać `Result`. Zbadajmy
dlaczego, a następnie omówmy sytuacje, w których kompilator nie może stwierdzić, że
niepowodzenie jest niemożliwe, ale ty jako człowiek możesz. Rozdział zakończy się
ogólnymi wytycznymi, jak zdecydować, czy panikować w kodzie biblioteki.

### Przykłady, kod prototypowy i testy

Gdy piszesz przykład ilustrujący jakąś koncepcję, dołączenie również
solidnego kodu obsługi błędów może uczynić przykład mniej czytelnym. W przykładach
rozumie się, że wywołanie metody takiej jak `unwrap`, która może panikować, jest przeznaczone jako
symbol zastępczy dla sposobu, w jaki chciałbyś, aby twoja aplikacja obsługiwała błędy, co może
się różnić w zależności od tego, co robi reszta twojego kodu.

Podobnie metody `unwrap` i `expect` są bardzo przydatne, gdy
prototypujesz i nie jesteś jeszcze gotowy zdecydować, jak obsługiwać błędy. Pozostawiają
wyraźne znaczniki w twoim kodzie na czas, gdy będziesz gotowy uczynić swój program bardziej
solidnym.

Jeśli wywołanie metody zawiedzie w teście, chciałbyś, aby cały test zawiódł, nawet jeśli
ta metoda nie jest funkcjonalnością testowaną. Ponieważ `panic!` jest sposobem, w jaki test
jest oznaczany jako niepowodzenie, wywołanie `unwrap` lub `expect` jest dokładnie tym, co powinno
się zdarzyć.

<!-- Old headings. Do not remove or links may break. -->

<a id="cases-in-which-you-have-more-information-than-the-compiler"></a>

### Gdy masz więcej informacji niż kompilator

Odpowiednie byłoby również wywołanie `expect`, gdy masz inną logikę,
która zapewnia, że `Result` będzie miał wartość `Ok`, ale logika nie jest
czymś, co kompilator rozumie. Nadal będziesz miał wartość `Result`, którą
musisz obsłużyć: Cokolwiek operacja, którą wywołujesz, nadal ma możliwość
niepowodzenia ogólnie, nawet jeśli jest to logicznie niemożliwe w twojej konkretnej
sytuacji. Jeśli możesz zapewnić przez ręczną inspekcję kodu, że nigdy nie
będziesz miał wariantu `Err`, całkowicie akceptowalne jest wywołanie `expect` i udokumentowanie
powodu, dla którego myślisz, że nigdy nie będziesz miał wariantu `Err` w tekście argumentu.
Oto przykład:

```rust
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-08-unwrap-that-cant-fail/src/main.rs:here}}
```

Tworzymy instancję `IpAddr` przez parsowanie zakodowanego na stałe ciągu. Widzimy,
że `127.0.0.1` jest poprawnym adresem IP, więc akceptowalne jest użycie `expect`
tutaj. Jednak posiadanie zakodowanego na stałe, poprawnego ciągu nie zmienia typu zwracanego
przez metodę `parse`: Nadal otrzymujemy wartość `Result`, a kompilator nadal
zmusi nas do obsługi `Result`, tak jakby wariant `Err` był możliwością,
ponieważ kompilator nie jest wystarczająco inteligentny, aby zobaczyć, że ten ciąg jest zawsze
poprawnym adresem IP. Gdyby ciąg adresu IP pochodził od użytkownika, a nie był
zakodowany na stałe w programie i dlatego _miał_ możliwość niepowodzenia,
zdecydowanie chcielibyśmy obsłużyć `Result` w bardziej solidny sposób.
Wspomnienie założenia, że ten adres IP jest zakodowany na stałe, skłoni nas do
zmiany `expect` na lepszy kod obsługi błędów, jeśli w przyszłości będziemy musieli uzyskać
adres IP z innego źródła.

### Wytyczne dotyczące obsługi błędów

Zaleca się, aby twój kod panikował, gdy możliwe jest, że twój kod może
znaleźć się w złym stanie. W tym kontekście _zły stan_ to sytuacja, gdy jakieś założenie,
gwarancja, kontrakt lub niezmiennik został złamany, na przykład gdy niepoprawne wartości,
sprzeczne wartości lub brakujące wartości są przekazywane do twojego kodu—plus jedno lub
więcej z poniższych:

- Zły stan to coś, co jest nieoczekiwane, w przeciwieństwie do czegoś, co
  prawdopodobnie będzie się zdarzać od czasu do czasu, jak użytkownik wprowadzający dane w złym
  formacie.
- Twój kod po tym punkcie musi polegać na tym, że nie jest w tym złym stanie,
  zamiast sprawdzać problem na każdym kroku.
- Nie ma dobrego sposobu na zakodowanie tej informacji w typach, których używasz. Przejdziemy
  przez przykład tego, co mamy na myśli w ["Kodowanie stanów i zachowania jako
  typów"][encoding]<!-- ignore --> w Rozdziale 18.

Jeśli ktoś wywołuje twój kod i przekazuje wartości, które nie mają sensu,
najlepiej jest zwrócić błąd, jeśli możesz, aby użytkownik biblioteki mógł zdecydować,
co chce zrobić w tym przypadku. Jednak w przypadkach, gdy kontynuowanie może być
niebezpieczne lub szkodliwe, najlepszym wyborem może być wywołanie `panic!` i zaalarmowanie
osoby używającej twojej biblioteki o błędzie w jej kodzie, aby mogła go naprawić
podczas rozwoju. Podobnie `panic!` jest często odpowiedni, jeśli wywołujesz
zewnętrzny kod, który jest poza twoją kontrolą i zwraca niepoprawny stan, którego
nie masz sposobu naprawić.

Jednak gdy niepowodzenie jest oczekiwane, bardziej odpowiednie jest zwrócenie `Result`
niż wykonanie wywołania `panic!`. Przykłady obejmują parser otrzymujący źle sformułowane
dane lub żądanie HTTP zwracające status wskazujący, że osiągnąłeś limit
szybkości. W tych przypadkach zwracanie `Result` wskazuje, że niepowodzenie jest
oczekiwaną możliwością, którą kod wywołujący musi zdecydować, jak obsłużyć.

Gdy twój kod wykonuje operację, która może narazić użytkownika na ryzyko, jeśli jest
wywoływana z nieprawidłowymi wartościami, twój kod powinien najpierw zweryfikować, czy wartości są poprawne
i panikować, jeśli wartości nie są poprawne. Dzieje się tak głównie ze względów bezpieczeństwa:
Próba operowania na nieprawidłowych danych może narazić twój kod na luki w zabezpieczeniach.
To jest główny powód, dla którego biblioteka standardowa wywoła `panic!`, jeśli spróbujesz
dostępu do pamięci poza zakresem: Próba dostępu do pamięci, która nie należy do
bieżącej struktury danych, jest powszechnym problemem bezpieczeństwa. Funkcje często mają
_kontrakty_: Ich zachowanie jest gwarantowane tylko wtedy, gdy dane wejściowe spełniają określone
wymagania. Panikowanie, gdy kontrakt jest naruszony, ma sens, ponieważ
naruszenie kontraktu zawsze wskazuje na błąd po stronie wywołującego i nie jest to rodzaj
błędu, który chciałbyś, aby kod wywołujący musiał jawnie obsługiwać. W rzeczywistości nie ma
rozsądnego sposobu, aby kod wywołujący mógł się odzyskać; _programiści_ wywołujący muszą
naprawić kod. Kontrakty dla funkcji, szczególnie gdy naruszenie spowoduje
panikę, powinny być wyjaśnione w dokumentacji API funkcji.

Jednak posiadanie wielu sprawdzeń błędów we wszystkich twoich funkcjach byłoby rozwlekłe
i irytujące. Na szczęście możesz użyć systemu typów Rusta (a tym samym sprawdzania
typów wykonywanego przez kompilator), aby wykonać wiele sprawdzeń za ciebie. Jeśli twoja
funkcja ma określony typ jako parametr, możesz kontynuować z logiką twojego kodu,
wiedząc, że kompilator już zapewnił, że masz poprawną
wartość. Na przykład, jeśli masz typ zamiast `Option`, twój program
oczekuje, że będzie miał _coś_, a nie _nic_. Twój kod wtedy nie musi
obsługiwać dwóch przypadków dla wariantów `Some` i `None`: Będzie miał tylko jeden
przypadek dla definitywnego posiadania wartości. Kod próbujący przekazać nic do twojej
funkcji nawet się nie skompiluje, więc twoja funkcja nie musi sprawdzać tego
przypadku w czasie wykonania. Innym przykładem jest użycie typu liczby całkowitej bez znaku, takiego jak
`u32`, który zapewnia, że parametr nigdy nie jest ujemny.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-custom-types-for-validation"></a>

### Niestandardowe typy do walidacji

Weźmy ideę użycia systemu typów Rusta, aby zapewnić, że mamy poprawną
wartość, o krok dalej i przyjrzyjmy się tworzeniu niestandardowego typu do walidacji.
Przypomnij sobie grę zgadywankę z Rozdziału 2, w której nasz kod prosił użytkownika o zgadnięcie
liczby między 1 a 100. Nigdy nie walidowaliśmy, że zgadywanie użytkownika było
między tymi liczbami przed sprawdzeniem go z naszą tajną liczbą; tylko
walidowaliśmy, że zgadywanie było dodatnie. W tym przypadku konsekwencje nie były
bardzo poważne: Nasze wyjście "Too high" lub "Too low" nadal byłoby poprawne. Ale
byłoby to użyteczne ulepszenie, aby prowadzić użytkownika w kierunku poprawnych zgadywań i mieć
różne zachowanie, gdy użytkownik zgaduje liczbę, która jest poza zakresem, w porównaniu
z sytuacją, gdy użytkownik wpisuje, na przykład, litery zamiast liczb.

Jednym ze sposobów na to byłoby parsowanie zgadywania jako `i32` zamiast tylko
`u32`, aby umożliwić potencjalnie liczby ujemne, a następnie dodanie sprawdzenia, czy
liczba jest w zakresie, w ten sposób:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-09-guess-out-of-range/src/main.rs:here}}
```

</Listing>

Wyrażenie `if` sprawdza, czy nasza wartość jest poza zakresem, informuje użytkownika
o problemie i wywołuje `continue`, aby rozpocząć następną iterację pętli
i poprosić o kolejne zgadywanie. Po wyrażeniu `if` możemy kontynuować
porównania między `guess` a tajną liczbą, wiedząc, że `guess` jest
między 1 a 100.

Jednak nie jest to idealne rozwiązanie: Gdyby było absolutnie krytyczne, aby
program działał tylko na wartościach między 1 a 100 i miał wiele funkcji
z tym wymaganiem, posiadanie takiego sprawdzenia w każdej funkcji byłoby
żmudne (i mogłoby wpłynąć na wydajność).

Zamiast tego możemy stworzyć nowy typ w dedykowanym module i umieścić walidacje
w funkcji, aby utworzyć instancję typu, zamiast powtarzać
walidacje wszędzie. W ten sposób bezpieczne jest dla funkcji używanie nowego typu
w ich sygnaturach i pewne używanie wartości, które otrzymują. Listing 9-13
pokazuje jeden sposób zdefiniowania typu `Guess`, który utworzy tylko instancję
`Guess`, jeśli funkcja `new` otrzyma wartość między 1 a 100.

<Listing number="9-13" caption="Typ `Guess`, który będzie kontynuował tylko z wartościami między 1 a 100" file-name="src/guessing_game.rs">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-13/src/guessing_game.rs}}
```

</Listing>

Zauważ, że ten kod w *src/guessing_game.rs* zależy od dodania deklaracji modułu
`mod guessing_game;` w *src/lib.rs*, której tutaj nie pokazaliśmy.
W pliku tego nowego modułu definiujemy strukturę o nazwie `Guess`, która ma
pole o nazwie `value`, które przechowuje `i32`. To tutaj liczba będzie
przechowywana.

Następnie implementujemy funkcję powiązaną o nazwie `new` na `Guess`, która tworzy
instancje wartości `Guess`. Funkcja `new` jest zdefiniowana tak, aby miała jeden
parametr o nazwie `value` typu `i32` i zwracała `Guess`. Kod w
ciele funkcji `new` testuje `value`, aby upewnić się, że jest między 1 a 100.
Jeśli `value` nie przejdzie tego testu, wykonujemy wywołanie `panic!`, które zaalarmuje
programistę piszącego kod wywołujący, że ma błąd, który musi
naprawić, ponieważ utworzenie `Guess` z `value` poza tym zakresem
naruszyłoby kontrakt, na którym polega `Guess::new`. Warunki, w których
`Guess::new` może panikować, powinny być omówione w jego publicznej dokumentacji
API; omówimy konwencje dokumentacji wskazujące możliwość
`panic!` w dokumentacji API, którą tworzysz w Rozdziale 14. Jeśli
`value` przejdzie test, tworzymy nowy `Guess` z jego polem `value` ustawionym
na parametr `value` i zwracamy `Guess`.

Następnie implementujemy metodę o nazwie `value`, która pożycza `self`, nie ma żadnych
innych parametrów i zwraca `i32`. Ten rodzaj metody jest czasami nazywany
_getterem_, ponieważ jego celem jest uzyskanie pewnych danych z jego pól i zwrócenie
ich. Ta publiczna metoda jest konieczna, ponieważ pole `value` struktury `Guess`
jest prywatne. Ważne jest, aby pole `value` było prywatne, aby
kod używający struktury `Guess` nie mógł ustawić `value` bezpośrednio: Kod
poza modułem `guessing_game` _musi_ użyć funkcji `Guess::new`, aby
utworzyć instancję `Guess`, zapewniając w ten sposób, że nie ma sposobu, aby
`Guess` miał `value`, które nie zostało sprawdzone przez warunki w
funkcji `Guess::new`.

Funkcja, która ma parametr lub zwraca tylko liczby między 1 a 100, mogłaby
wtedy zadeklarować w swojej sygnaturze, że przyjmuje lub zwraca `Guess` zamiast
`i32` i nie musiałaby wykonywać żadnych dodatkowych sprawdzeń w swoim ciele.

## Podsumowanie

Funkcje obsługi błędów Rusta są zaprojektowane, aby pomóc ci pisać bardziej solidny kod.
Makro `panic!` sygnalizuje, że twój program jest w stanie, którego nie może obsłużyć, i
pozwala ci powiedzieć procesowi, aby się zatrzymał, zamiast próbować kontynuować z nieprawidłowymi lub
niepoprawnymi wartościami. Enum `Result` używa systemu typów Rusta, aby wskazać, że
operacje mogą zawieść w sposób, z którego twój kod może się odzyskać. Możesz użyć
`Result`, aby powiedzieć kodowi, który wywołuje twój kod, że musi obsłużyć potencjalny
sukces lub niepowodzenie. Używanie `panic!` i `Result` w odpowiednich
sytuacjach sprawi, że twój kod będzie bardziej niezawodny w obliczu nieuniknionych problemów.

Teraz, gdy zobaczyłeś użyteczne sposoby, w jakie biblioteka standardowa używa generyków z
enumami `Option` i `Result`, porozmawiamy o tym, jak działają generyki i jak możesz
ich używać w swoim kodzie.

[encoding]: ch18-03-oo-design-patterns.html#encoding-states-and-behavior-as-types
