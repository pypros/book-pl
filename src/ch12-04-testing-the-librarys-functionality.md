<!-- Old headings. Do not remove or links may break. -->
<a id="developing-the-librarys-functionality-with-test-driven-development"></a>

## Dodawanie funkcjonalności z rozwojem sterowanym testami

Teraz, gdy mamy logikę wyszukiwania w _src/lib.rs_ oddzieloną od funkcji `main`,
znacznie łatwiej jest pisać testy dla podstawowej funkcjonalności naszego
kodu. Możemy wywoływać funkcje bezpośrednio z różnymi argumentami i sprawdzać wartości zwracane
bez konieczności wywoływania naszego pliku binarnego z wiersza poleceń.

W tej sekcji dodamy logikę wyszukiwania do programu `minigrep` używając
procesu rozwoju sterowanego testami (TDD) z następującymi krokami:

1. Napisz test, który nie przechodzi i uruchom go, aby upewnić się, że nie przechodzi z powodu, którego
   oczekujesz.
2. Napisz lub zmodyfikuj tylko tyle kodu, aby nowy test przeszedł.
3. Zrefaktoryzuj kod, który właśnie dodałeś lub zmieniłeś i upewnij się, że testy nadal
   przechodzą.
4. Powtórz od kroku 1!

Chociaż to tylko jeden z wielu sposobów pisania oprogramowania, TDD może pomóc w kierowaniu
projektowaniem kodu. Pisanie testu przed napisaniem kodu, który sprawia, że test przechodzi,
pomaga utrzymać wysokie pokrycie testami przez cały proces.

Przetestujemy implementację funkcjonalności, która faktycznie wykona
wyszukiwanie ciągu zapytania w zawartości pliku i wygeneruje listę
linii pasujących do zapytania. Dodamy tę funkcjonalność w funkcji o nazwie
`search`.

### Pisanie nieudanego testu

W _src/lib.rs_ dodamy moduł `tests` z funkcją testową, jak zrobiliśmy w
[Rozdziale 11][ch11-anatomy]<!-- ignore -->. Funkcja testowa określa
zachowanie, które chcemy, aby miała funkcja `search`: Przyjmie zapytanie i
tekst do przeszukania i zwróci tylko linie z tekstu, które zawierają
zapytanie. Listing 12-15 pokazuje ten test.

<Listing number="12-15" file-name="src/lib.rs" caption="Tworzenie nieudanego testu dla funkcji `search` dla funkcjonalności, którą chcielibyśmy mieć">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-15/src/lib.rs:here}}
```

</Listing>

Ten test wyszukuje ciąg `"duct"`. Tekst, który przeszukujemy, to trzy
linie, z których tylko jedna zawiera `"duct"` (zauważ, że ukośnik odwrotny po
otwierającym cudzysłowie mówi Rustowi, aby nie umieszczał znaku nowej linii na początku
zawartości tego literału ciągu). Twierdzimy, że wartość zwrócona z
funkcji `search` zawiera tylko linię, której oczekujemy.

Jeśli uruchomimy ten test, obecnie nie przejdzie, ponieważ makro `unimplemented!`
wywołuje panikę z komunikatem "not implemented". Zgodnie z zasadami TDD
zrobimy mały krok, dodając tylko tyle kodu, aby test nie wywołał paniki
podczas wywoływania funkcji, definiując funkcję `search` tak, aby zawsze zwracała
pusty wektor, jak pokazano w Listingu 12-16. Wtedy test powinien się skompilować i nie przejść,
ponieważ pusty wektor nie pasuje do wektora zawierającego linię `"safe,
fast, productive."`.

<Listing number="12-16" file-name="src/lib.rs" caption="Definiowanie tylko tyle funkcji `search`, aby jej wywołanie nie wywołało paniki">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-16/src/lib.rs:here}}
```

</Listing>

Teraz omówmy, dlaczego musimy zdefiniować jawny czas życia `'a` w
sygnaturze `search` i użyć tego czasu życia z argumentem `contents` i
wartością zwracaną. Przypomnij sobie w [Rozdziale 10][ch10-lifetimes]<!-- ignore -->, że
parametry czasu życia określają, który czas życia argumentu jest połączony z
czasem życia wartości zwracanej. W tym przypadku wskazujemy, że zwrócony
wektor powinien zawierać wycinki ciągów, które odwołują się do wycinków argumentu
`contents` (a nie argumentu `query`).

Innymi słowy, mówimy Rustowi, że dane zwrócone przez funkcję `search`
będą żyły tak długo, jak dane przekazane do funkcji `search` w
argumencie `contents`. To jest ważne! Dane, do których odwołuje się wycinek, muszą
być ważne, aby odwołanie było ważne; jeśli kompilator założy, że tworzymy
wycinki ciągów z `query`, a nie z `contents`, wykona sprawdzanie bezpieczeństwa
niepoprawnie.

Jeśli zapomnimy o adnotacjach czasu życia i spróbujemy skompilować tę funkcję, otrzymamy
ten błąd:

```console
{{#include ../listings/ch12-an-io-project/output-only-02-missing-lifetimes/output.txt}}
```

Rust nie może wiedzieć, którego z dwóch parametrów potrzebujemy dla wyjścia, więc musimy
powiedzieć mu to jawnie. Zauważ, że tekst pomocy sugeruje określenie tego samego
parametru czasu życia dla wszystkich parametrów i typu wyjściowego, co jest
niepoprawne! Ponieważ `contents` jest parametrem, który zawiera cały nasz tekst
i chcemy zwrócić części tego tekstu, które pasują, wiemy, że `contents` jest
jedynym parametrem, który powinien być połączony z wartością zwracaną za pomocą
składni czasu życia.

Inne języki programowania nie wymagają łączenia argumentów z wartościami zwracanymi
w sygnaturze, ale ta praktyka stanie się łatwiejsza z czasem. Możesz
porównać ten przykład z przykładami w sekcji ["Walidacja referencji
za pomocą czasów życia"][validating-references-with-lifetimes]<!-- ignore -->
w Rozdziale 10.

### Pisanie kodu, aby test przeszedł

Obecnie nasz test nie przechodzi, ponieważ zawsze zwracamy pusty wektor. Aby to naprawić
i zaimplementować `search`, nasz program musi wykonać następujące kroki:

1. Iterować przez każdą linię zawartości.
2. Sprawdzić, czy linia zawiera nasz ciąg zapytania.
3. Jeśli tak, dodać ją do listy wartości, które zwracamy.
4. Jeśli nie, nic nie robić.
5. Zwrócić listę wyników, które pasują.

Przejdźmy przez każdy krok, zaczynając od iteracji przez linie.

#### Iteracja przez linie za pomocą metody `lines`

Rust ma pomocną metodę do obsługi iteracji linijka po linijce ciągów,
wygodnie nazwaną `lines`, która działa jak pokazano w Listingu 12-17. Zauważ, że
to jeszcze się nie skompiluje.

<Listing number="12-17" file-name="src/lib.rs" caption="Iteracja przez każdą linię w `contents`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-17/src/lib.rs:here}}
```

</Listing>

Metoda `lines` zwraca iterator. Porozmawiamy o iteratorach szczegółowo w
[Rozdziale 13][ch13-iterators]<!-- ignore -->. Ale przypomnij sobie, że widziałeś ten sposób
używania iteratora w [Listingu 3-5][ch3-iter]<!-- ignore -->, gdzie użyliśmy
pętli `for` z iteratorem, aby uruchomić jakiś kod na każdym elemencie w kolekcji.

#### Wyszukiwanie zapytania w każdej linii

Następnie sprawdzimy, czy bieżąca linia zawiera nasz ciąg zapytania.
Na szczęście ciągi mają pomocną metodę o nazwie `contains`, która to robi za
nas! Dodaj wywołanie metody `contains` w funkcji `search`, jak pokazano w
Listingu 12-18. Zauważ, że to nadal się nie skompiluje.

<Listing number="12-18" file-name="src/lib.rs" caption="Dodawanie funkcjonalności, aby sprawdzić, czy linia zawiera ciąg w `query`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-18/src/lib.rs:here}}
```

</Listing>

W tej chwili budujemy funkcjonalność. Aby kod się skompilował,
musimy zwrócić wartość z ciała, jak wskazaliśmy, że zrobimy w sygnaturze funkcji.

#### Przechowywanie pasujących linii

Aby zakończyć tę funkcję, potrzebujemy sposobu na przechowanie pasujących linii, które chcemy
zwrócić. W tym celu możemy utworzyć mutowalny wektor przed pętlą `for` i
wywołać metodę `push`, aby przechować `line` w wektorze. Po pętli `for`
zwracamy wektor, jak pokazano w Listingu 12-19.

<Listing number="12-19" file-name="src/lib.rs" caption="Przechowywanie linii, które pasują, abyśmy mogli je zwrócić">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:here}}
```

</Listing>

Teraz funkcja `search` powinna zwracać tylko linie zawierające `query`,
a nasz test powinien przejść. Uruchommy test:

```console
{{#include ../listings/ch12-an-io-project/listing-12-19/output.txt}}
```

Nasz test przeszedł, więc wiemy, że działa!

W tym momencie moglibyśmy rozważyć możliwości refaktoryzacji
implementacji funkcji wyszukiwania, zachowując przechodzące testy, aby
utrzymać tę samą funkcjonalność. Kod w funkcji wyszukiwania nie jest zbyt zły,
ale nie wykorzystuje niektórych przydatnych funkcji iteratorów. Wrócimy
do tego przykładu w [Rozdziale 13][ch13-iterators]<!-- ignore -->, gdzie
zbadamy iteratory szczegółowo i przyjrzymy się, jak go ulepszyć.

Teraz cały program powinien działać! Wypróbujmy go, najpierw ze słowem, które
powinno zwrócić dokładnie jedną linię z wiersza Emily Dickinson: _frog_.

```console
{{#include ../listings/ch12-an-io-project/no-listing-02-using-search-in-run/output.txt}}
```

Świetnie! Teraz wypróbujmy słowo, które będzie pasować do wielu linii, jak _body_:

```console
{{#include ../listings/ch12-an-io-project/output-only-03-multiple-matches/output.txt}}
```

I na koniec upewnijmy się, że nie otrzymamy żadnych linii, gdy wyszukujemy
słowo, którego nie ma nigdzie w wierszu, takie jak _monomorphization_:

```console
{{#include ../listings/ch12-an-io-project/output-only-04-no-matches/output.txt}}
```

Doskonale! Zbudowaliśmy własną mini wersję klasycznego narzędzia i nauczyliśmy się wiele
o tym, jak strukturyzować aplikacje. Nauczyliśmy się również trochę o wejściu
i wyjściu plików, czasach życia, testowaniu i parsowaniu wiersza poleceń.

Aby uzupełnić ten projekt, krótko pokażemy, jak pracować ze
zmiennymi środowiskowymi i jak drukować do standardowego błędu, co jest
przydatne podczas pisania programów wiersza poleceń.

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[ch11-anatomy]: ch11-01-writing-tests.html#the-anatomy-of-a-test-function
[ch10-lifetimes]: ch10-03-lifetime-syntax.html
[ch3-iter]: ch03-05-control-flow.html#looping-through-a-collection-with-for
[ch13-iterators]: ch13-02-iterators.html
