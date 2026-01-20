## Ścieżki do odwoływania się do elementu w drzewie modułów

Aby pokazać Rustowi, gdzie znaleźć element w drzewie modułów, używamy ścieżki w ten sam
sposób, w jaki używamy ścieżki podczas nawigacji po systemie plików. Aby wywołać funkcję, musimy
znać jej ścieżkę.

Ścieżka może przyjąć dwie formy:

- _Ścieżka bezwzględna_ to pełna ścieżka zaczynająca się od korzenia crate'a; dla kodu
  z zewnętrznego crate'a ścieżka bezwzględna zaczyna się od nazwy crate'a, a dla
  kodu z bieżącego crate'a zaczyna się od literału `crate`.
- _Ścieżka względna_ zaczyna się od bieżącego modułu i używa `self`, `super` lub
  identyfikatora w bieżącym module.

Zarówno ścieżki bezwzględne, jak i względne są następowane przez jeden lub więcej identyfikatorów
oddzielonych podwójnymi dwukropkami (`::`).

Wracając do Listingu 7-1, powiedzmy, że chcemy wywołać funkcję `add_to_waitlist`.
To jest to samo, co pytanie: Jaka jest ścieżka funkcji `add_to_waitlist`?
Listing 7-3 zawiera Listing 7-1 z usuniętymi niektórymi modułami i funkcjami.

Pokażemy dwa sposoby wywołania funkcji `add_to_waitlist` z nowej funkcji,
`eat_at_restaurant`, zdefiniowanej w korzeniu crate'a. Te ścieżki są poprawne, ale
jest jeszcze jeden problem, który uniemożliwi skompilowanie tego przykładu
w obecnej formie. Wyjaśnimy dlaczego za chwilę.

Funkcja `eat_at_restaurant` jest częścią publicznego API naszego crate'a biblioteki, więc
oznaczamy ją słowem kluczowym `pub`. W sekcji ["Eksponowanie ścieżek za pomocą słowa kluczowego `pub`"][pub]<!-- ignore --> omówimy bardziej szczegółowo `pub`.

<Listing number="7-3" file-name="src/lib.rs" caption="Wywoływanie funkcji `add_to_waitlist` używając ścieżek bezwzględnych i względnych">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-03/src/lib.rs}}
```

</Listing>

Pierwszy raz wywołujemy funkcję `add_to_waitlist` w `eat_at_restaurant`,
używamy ścieżki bezwzględnej. Funkcja `add_to_waitlist` jest zdefiniowana w tym samym
crate'ie co `eat_at_restaurant`, co oznacza, że możemy użyć słowa kluczowego `crate`, aby
rozpocząć ścieżkę bezwzględną. Następnie dołączamy każdy z kolejnych modułów, aż
dotrzemy do `add_to_waitlist`. Możesz wyobrazić sobie system plików o tej samej
strukturze: Określilibyśmy ścieżkę `/front_of_house/hosting/add_to_waitlist`, aby
uruchomić program `add_to_waitlist`; używanie nazwy `crate` do rozpoczęcia od
korzenia crate'a jest jak używanie `/` do rozpoczęcia od korzenia systemu plików w twoim shellu.

Drugi raz wywołujemy `add_to_waitlist` w `eat_at_restaurant`, używamy
ścieżki względnej. Ścieżka zaczyna się od `front_of_house`, nazwy modułu
zdefiniowanego na tym samym poziomie drzewa modułów co `eat_at_restaurant`. Tutaj
odpowiednik systemu plików to użycie ścieżki
`front_of_house/hosting/add_to_waitlist`. Rozpoczęcie od nazwy modułu oznacza,
że ścieżka jest względna.

Wybór, czy użyć ścieżki względnej, czy bezwzględnej, to decyzja, którą podejmiesz
na podstawie swojego projektu i zależy od tego, czy bardziej prawdopodobne jest, że przeniesiesz
kod definicji elementu oddzielnie od kodu, który używa
elementu, czy razem z nim. Na przykład, gdybyśmy przenieśli moduł `front_of_house` i
funkcję `eat_at_restaurant` do modułu o nazwie `customer_experience`, musielibyśmy
zaktualizować ścieżkę bezwzględną do `add_to_waitlist`, ale ścieżka względna
nadal byłaby poprawna. Jednak gdybyśmy przenieśli funkcję `eat_at_restaurant`
oddzielnie do modułu o nazwie `dining`, ścieżka bezwzględna do
wywołania `add_to_waitlist` pozostałaby taka sama, ale ścieżka względna musiałaby
zostać zaktualizowana. Naszą preferencją ogólnie jest określanie ścieżek bezwzględnych, ponieważ jest
bardziej prawdopodobne, że będziemy chcieli przenosić definicje kodu i wywołania elementów niezależnie od
siebie.

Spróbujmy skompilować Listing 7-3 i dowiedzieć się, dlaczego jeszcze się nie kompiluje!
Błędy, które otrzymujemy, są pokazane w Listingu 7-4.

<Listing number="7-4" caption="Błędy kompilatora z budowania kodu w Listingu 7-3">

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-03/output.txt}}
```

</Listing>

Komunikaty błędów mówią, że moduł `hosting` jest prywatny. Innymi słowy,
mamy poprawne ścieżki dla modułu `hosting` i funkcji `add_to_waitlist`,
ale Rust nie pozwoli nam ich użyć, ponieważ nie ma dostępu do
prywatnych sekcji. W Rust wszystkie elementy (funkcje, metody, struktury, enumy,
moduły i stałe) są domyślnie prywatne dla modułów nadrzędnych. Jeśli chcesz
uczynić element, taki jak funkcja lub struktura, prywatnym, umieszczasz go w module.

Elementy w module nadrzędnym nie mogą używać prywatnych elementów wewnątrz modułów potomnych, ale
elementy w modułach potomnych mogą używać elementów w swoich modułach przodków. Dzieje się tak,
ponieważ moduły potomne opakowują i ukrywają swoje szczegóły implementacji, ale moduły
potomne mogą widzieć kontekst, w którym są zdefiniowane. Kontynuując naszą
metaforę, pomyśl o zasadach prywatności jako o biurze zaplecza
restauracji: To, co się tam dzieje, jest prywatne dla klientów restauracji, ale
menedżerowie biura mogą widzieć i robić wszystko w restauracji, którą prowadzą.

Rust wybrał, aby system modułów działał w ten sposób, aby ukrywanie wewnętrznych
szczegółów implementacji było domyślne. W ten sposób wiesz, które części
wewnętrznego kodu możesz zmienić bez łamania zewnętrznego kodu. Jednak Rust
daje ci opcję eksponowania wewnętrznych części kodu modułów potomnych do zewnętrznych
modułów przodków przez użycie słowa kluczowego `pub`, aby uczynić element publicznym.

### Eksponowanie ścieżek za pomocą słowa kluczowego `pub`

Wróćmy do błędu w Listingu 7-4, który powiedział nam, że moduł `hosting` jest
prywatny. Chcemy, aby funkcja `eat_at_restaurant` w module nadrzędnym miała
dostęp do funkcji `add_to_waitlist` w module potomnym, więc oznaczamy
moduł `hosting` słowem kluczowym `pub`, jak pokazano w Listingu 7-5.

<Listing number="7-5" file-name="src/lib.rs" caption="Deklarowanie modułu `hosting` jako `pub`, aby użyć go z `eat_at_restaurant`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-05/src/lib.rs:here}}
```

</Listing>

Niestety, kod w Listingu 7-5 nadal skutkuje błędami kompilatora, jak
pokazano w Listingu 7-6.

<Listing number="7-6" caption="Błędy kompilatora z budowania kodu w Listingu 7-5">

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-05/output.txt}}
```

</Listing>

Co się stało? Dodanie słowa kluczowego `pub` przed `mod hosting` czyni
moduł publicznym. Dzięki tej zmianie, jeśli możemy uzyskać dostęp do `front_of_house`, możemy
uzyskać dostęp do `hosting`. Ale _zawartość_ `hosting` jest nadal prywatna; uczynienie
modułu publicznym nie czyni jego zawartości publiczną. Słowo kluczowe `pub` na module
tylko pozwala kodowi w jego modułach przodków odwoływać się do niego, a nie uzyskiwać dostępu do jego wewnętrznego kodu.
Ponieważ moduły są kontenerami, nie możemy zrobić wiele, tylko czyniąc
moduł publicznym; musimy pójść dalej i wybrać, aby uczynić jeden lub więcej
elementów w module również publicznymi.

Błędy w Listingu 7-6 mówią, że funkcja `add_to_waitlist` jest prywatna.
Zasady prywatności dotyczą również struktur, enumów, funkcji i metod, a także
modułów.

Uczyńmy również funkcję `add_to_waitlist` publiczną przez dodanie słowa kluczowego `pub`
przed jej definicją, jak w Listingu 7-7.

<Listing number="7-7" file-name="src/lib.rs" caption="Dodanie słowa kluczowego `pub` do `mod hosting` i `fn add_to_waitlist` pozwala nam wywołać funkcję z `eat_at_restaurant`.">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-07/src/lib.rs:here}}
```

</Listing>

Teraz kod się skompiluje! Aby zobaczyć, dlaczego dodanie słowa kluczowego `pub` pozwala nam użyć
tych ścieżek w `eat_at_restaurant` w odniesieniu do zasad prywatności, przyjrzyjmy się
ścieżkom bezwzględnym i względnym.

W ścieżce bezwzględnej zaczynamy od `crate`, korzenia drzewa modułów naszego crate'a.
Moduł `front_of_house` jest zdefiniowany w korzeniu crate'a. Chociaż
`front_of_house` nie jest publiczny, ponieważ funkcja `eat_at_restaurant` jest
zdefiniowana w tym samym module co `front_of_house` (to znaczy `eat_at_restaurant`
i `front_of_house` są rodzeństwem), możemy odwoływać się do `front_of_house` z
`eat_at_restaurant`. Następnie jest moduł `hosting` oznaczony `pub`. Możemy
uzyskać dostęp do modułu nadrzędnego `hosting`, więc możemy uzyskać dostęp do `hosting`. Na koniec
funkcja `add_to_waitlist` jest oznaczona `pub` i możemy uzyskać dostęp do jej modułu
nadrzędnego, więc to wywołanie funkcji działa!

W ścieżce względnej logika jest taka sama jak w ścieżce bezwzględnej, z wyjątkiem
pierwszego kroku: Zamiast zaczynać od korzenia crate'a, ścieżka zaczyna się od
`front_of_house`. Moduł `front_of_house` jest zdefiniowany w tym samym module
co `eat_at_restaurant`, więc ścieżka względna zaczynająca się od modułu, w którym
`eat_at_restaurant` jest zdefiniowany, działa. Następnie, ponieważ `hosting` i
`add_to_waitlist` są oznaczone `pub`, reszta ścieżki działa i to
wywołanie funkcji jest poprawne!

Jeśli planujesz udostępnić swój crate biblioteki, aby inne projekty mogły używać twojego
kodu, twoje publiczne API jest twoim kontraktem z użytkownikami twojego crate'a, który określa,
jak mogą wchodzić w interakcję z twoim kodem. Jest wiele rozważań dotyczących
zarządzania zmianami w twoim publicznym API, aby ułatwić ludziom zależność od
twojego crate'a. Te rozważania wykraczają poza zakres tej książki; jeśli jesteś
zainteresowany tym tematem, zobacz [Wytyczne API Rusta][api-guidelines].

> #### Najlepsze praktyki dla pakietów z plikiem binarnym i biblioteką
>
> Wspomnieliśmy, że pakiet może zawierać zarówno korzeń binarnego crate'a _src/main.rs_,
> jak i korzeń crate'a biblioteki _src/lib.rs_, a oba crate'y będą miały
> domyślnie nazwę pakietu. Zazwyczaj pakiety z tym wzorcem
> zawierającym zarówno bibliotekę, jak i binarny crate, będą miały tylko tyle kodu w
> binarnym crate'ie, aby uruchomić plik wykonywalny, który wywołuje kod zdefiniowany w crate'ie
> biblioteki. To pozwala innym projektom korzystać z większości funkcjonalności, którą
> pakiet zapewnia, ponieważ kod crate'a biblioteki może być współdzielony.
>
> Drzewo modułów powinno być zdefiniowane w _src/lib.rs_. Następnie wszystkie publiczne elementy mogą
> być używane w binarnym crate'ie przez rozpoczęcie ścieżek od nazwy pakietu.
> Binarny crate staje się użytkownikiem crate'a biblioteki tak jak całkowicie
> zewnętrzny crate używałby crate'a biblioteki: Może używać tylko publicznego API.
> To pomaga ci zaprojektować dobre API; nie tylko jesteś autorem, ale jesteś
> również klientem!
>
> W [Rozdziale 12][ch12]<!-- ignore --> zademonstrujemy tę praktykę organizacyjną
> z programem wiersza poleceń, który będzie zawierał zarówno binarny crate,
> jak i crate biblioteki.

### Rozpoczynanie ścieżek względnych od `super`

Możemy konstruować ścieżki względne, które zaczynają się w module nadrzędnym, a nie
w bieżącym module lub korzeniu crate'a, używając `super` na początku
ścieżki. To jest jak rozpoczęcie ścieżki systemu plików składnią `..`, która oznacza
przejście do katalogu nadrzędnego. Używanie `super` pozwala nam odwoływać się do elementu,
o którym wiemy, że jest w module nadrzędnym, co może ułatwić reorganizację drzewa
modułów, gdy moduł jest ściśle powiązany z rodzicem, ale rodzic
może zostać przeniesiony gdzie indziej w drzewie modułów pewnego dnia.

Rozważ kod w Listingu 7-8, który modeluje sytuację, w której szef kuchni
naprawia niepoprawne zamówienie i osobiście przynosi je klientowi.
Funkcja `fix_incorrect_order` zdefiniowana w module `back_of_house` wywołuje
funkcję `deliver_order` zdefiniowaną w module nadrzędnym przez określenie ścieżki do
`deliver_order`, zaczynając od `super`.

<Listing number="7-8" file-name="src/lib.rs" caption="Wywoływanie funkcji używając ścieżki względnej zaczynającej się od `super`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-08/src/lib.rs}}
```

</Listing>

Funkcja `fix_incorrect_order` jest w module `back_of_house`, więc możemy
użyć `super`, aby przejść do modułu nadrzędnego `back_of_house`, którym w tym przypadku
jest `crate`, korzeń. Stamtąd szukamy `deliver_order` i go znajdujemy.
Sukces! Myślimy, że moduł `back_of_house` i funkcja `deliver_order`
prawdopodobnie pozostaną w tej samej relacji do siebie i zostaną przeniesione
razem, gdybyśmy zdecydowali się zreorganizować drzewo modułów crate'a. Dlatego
użyliśmy `super`, abyśmy mieli mniej miejsc do aktualizacji kodu w przyszłości, jeśli
ten kod zostanie przeniesiony do innego modułu.

### Czynienie struktur i enumów publicznymi

Możemy również użyć `pub`, aby oznaczyć struktury i enumy jako publiczne, ale jest kilka
dodatkowych szczegółów dotyczących użycia `pub` ze strukturami i enumami. Jeśli użyjemy `pub`
przed definicją struktury, uczynimy strukturę publiczną, ale pola struktury
nadal będą prywatne. Możemy uczynić każde pole publicznym lub nie w zależności od
przypadku. W Listingu 7-9 zdefiniowaliśmy publiczną strukturę `back_of_house::Breakfast`
z publicznym polem `toast`, ale prywatnym polem `seasonal_fruit`. To modeluje
przypadek w restauracji, gdzie klient może wybrać rodzaj chleba, który
jest podawany z posiłkiem, ale szef kuchni decyduje, które owoce towarzyszą posiłkowi na podstawie
tego, co jest w sezonie i w magazynie. Dostępne owoce zmieniają się szybko, więc
klienci nie mogą wybrać owoców ani nawet zobaczyć, które owoce dostaną.

<Listing number="7-9" file-name="src/lib.rs" caption="Struktura z niektórymi polami publicznymi i niektórymi prywatnymi">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-09/src/lib.rs}}
```

</Listing>

Ponieważ pole `toast` w strukturze `back_of_house::Breakfast` jest publiczne,
w `eat_at_restaurant` możemy pisać i czytać pole `toast` używając notacji
kropkowej. Zauważ, że nie możemy użyć pola `seasonal_fruit` w
`eat_at_restaurant`, ponieważ `seasonal_fruit` jest prywatne. Spróbuj odkomentować
linię modyfikującą wartość pola `seasonal_fruit`, aby zobaczyć, jaki błąd otrzymasz!

Zauważ również, że ponieważ `back_of_house::Breakfast` ma prywatne pole,
struktura musi zapewnić publiczną funkcję powiązaną, która konstruuje
instancję `Breakfast` (nazwaliśmy ją tutaj `summer`). Gdyby `Breakfast` nie
miał takiej funkcji, nie moglibyśmy utworzyć instancji `Breakfast` w
`eat_at_restaurant`, ponieważ nie moglibyśmy ustawić wartości prywatnego
pola `seasonal_fruit` w `eat_at_restaurant`.

W przeciwieństwie, jeśli uczynimy enum publicznym, wszystkie jego warianty są wtedy publiczne.
Potrzebujemy tylko `pub` przed słowem kluczowym `enum`, jak pokazano w Listingu 7-10.

<Listing number="7-10" file-name="src/lib.rs" caption="Oznaczenie enuma jako publicznego czyni wszystkie jego warianty publicznymi.">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-10/src/lib.rs}}
```

</Listing>

Ponieważ uczyniliśmy enum `Appetizer` publicznym, możemy użyć wariantów `Soup` i `Salad`
w `eat_at_restaurant`.

Enumy nie są bardzo użyteczne, chyba że ich warianty są publiczne; byłoby irytujące
musieć adnotować wszystkie warianty enuma `pub` w każdym przypadku, więc domyślnie
warianty enuma są publiczne. Struktury są często użyteczne bez tego, aby ich
pola były publiczne, więc pola struktur podążają za ogólną zasadą, że wszystko
jest domyślnie prywatne, chyba że jest adnotowane `pub`.

Jest jeszcze jedna sytuacja dotycząca `pub`, której nie omówiliśmy, a to jest
nasza ostatnia funkcja systemu modułów: słowo kluczowe `use`. Omówimy `use` samo w sobie
najpierw, a następnie pokażemy, jak połączyć `pub` i `use`.

[pub]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword
[api-guidelines]: https://rust-lang.github.io/api-guidelines/
[ch12]: ch12-00-an-io-project.html
