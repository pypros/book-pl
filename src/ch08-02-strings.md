## Przechowywanie tekstu zakodowanego w UTF-8 za pomocą łańcuchów

Rozmawialiśmy o łańcuchach w Rozdziale 4, ale teraz przyjrzymy się im bardziej dogłębnie.
Nowi Rustowcy często utykają na łańcuchach z kombinacji trzech
powodów: skłonność Rusta do eksponowania możliwych błędów, łańcuchy są bardziej
skomplikowaną strukturą danych, niż wielu programistów im przypisuje, i
UTF-8. Te czynniki łączą się w sposób, który może wydawać się trudny, gdy
przychodzisz z innych języków programowania.

Omawiamy łańcuchy w kontekście kolekcji, ponieważ łańcuchy są
implementowane jako kolekcja bajtów, plus niektóre metody zapewniające użyteczną
funkcjonalność, gdy te bajty są interpretowane jako tekst. W tej sekcji
porozmawiamy o operacjach na `String`, które ma każdy typ kolekcji, takich jak
tworzenie, aktualizowanie i czytanie. Omówimy również sposoby, w jakie `String`
różni się od innych kolekcji, mianowicie, jak indeksowanie do `String` jest
skomplikowane przez różnice między tym, jak ludzie i komputery interpretują
dane `String`.

<!-- Old headings. Do not remove or links may break. -->

<a id="what-is-a-string"></a>

### Definiowanie łańcuchów

Najpierw zdefiniujemy, co mamy na myśli przez termin _łańcuch_. Rust ma tylko jeden typ łańcucha
w języku podstawowym, którym jest wycinek łańcucha `str`, który jest zwykle widziany
w swojej wypożyczonej formie, `&str`. W Rozdziale 4 rozmawialiśmy o wycinkach łańcuchów,
które są referencjami do jakichś danych łańcucha zakodowanych w UTF-8 przechowywanych gdzie indziej. Literały
łańcuchowe, na przykład, są przechowywane w pliku binarnym programu i dlatego są
wycinkami łańcuchów.

Typ `String`, który jest dostarczany przez bibliotekę standardową Rusta, a nie
zakodowany w języku podstawowym, jest rosnącym, mutowalnym, posiadanym, zakodowanym w UTF-8
typem łańcucha. Gdy Rustowcy odnoszą się do "łańcuchów" w Rust, mogą
odnosić się albo do typu `String`, albo do typu wycinka łańcucha `&str`, a nie tylko do jednego
z tych typów. Chociaż ta sekcja dotyczy głównie `String`, oba typy są
intensywnie używane w bibliotece standardowej Rusta, a zarówno `String`, jak i wycinki łańcuchów
są zakodowane w UTF-8.

### Tworzenie nowego łańcucha

Wiele tych samych operacji dostępnych z `Vec<T>` jest również dostępnych z `String`,
ponieważ `String` jest faktycznie implementowany jako opakowanie wokół wektora
bajtów z dodatkowymi gwarancjami, ograniczeniami i możliwościami. Przykładem
funkcji, która działa w ten sam sposób z `Vec<T>` i `String`, jest funkcja `new`
do utworzenia instancji, pokazana w Listingu 8-11.

<Listing number="8-11" caption="Tworzenie nowego, pustego `String`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-11/src/main.rs:here}}
```

</Listing>

Ta linia tworzy nowy, pusty łańcuch o nazwie `s`, do którego możemy następnie załadować
dane. Często będziemy mieli jakieś początkowe dane, od których chcemy zacząć
łańcuch. W tym celu używamy metody `to_string`, która jest dostępna dla każdego typu,
który implementuje trait `Display`, jak robią to literały łańcuchowe. Listing 8-12 pokazuje
dwa przykłady.

<Listing number="8-12" caption="Używanie metody `to_string` do utworzenia `String` z literału łańcuchowego">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-12/src/main.rs:here}}
```

</Listing>

Ten kod tworzy łańcuch zawierający `initial contents`.

Możemy również użyć funkcji `String::from` do utworzenia `String` z literału
łańcuchowego. Kod w Listingu 8-13 jest równoważny kodowi w Listingu 8-12,
który używa `to_string`.

<Listing number="8-13" caption="Używanie funkcji `String::from` do utworzenia `String` z literału łańcuchowego">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-13/src/main.rs:here}}
```

</Listing>

Ponieważ łańcuchy są używane do wielu rzeczy, możemy użyć wielu różnych generycznych
API dla łańcuchów, zapewniając nam wiele opcji. Niektóre z nich mogą wydawać się
zbędne, ale wszystkie mają swoje miejsce! W tym przypadku `String::from` i
`to_string` robią to samo, więc który wybierzesz, to kwestia stylu i
czytelności.

Pamiętaj, że łańcuchy są zakodowane w UTF-8, więc możemy dołączyć do nich dowolne poprawnie zakodowane
dane, jak pokazano w Listingu 8-14.

<Listing number="8-14" caption="Przechowywanie powitań w różnych językach w łańcuchach">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:here}}
```

</Listing>

Wszystkie te są poprawnymi wartościami `String`.

### Aktualizowanie łańcucha

`String` może rosnąć w rozmiarze, a jego zawartość może się zmieniać, tak jak zawartość
`Vec<T>`, jeśli wpychasz do niego więcej danych. Dodatkowo możesz wygodnie
użyć operatora `+` lub makra `format!` do konkatenacji wartości `String`.

<!-- Old headings. Do not remove or links may break. -->

<a id="appending-to-a-string-with-push_str-and-push"></a>

#### Dołączanie za pomocą `push_str` lub `push`

Możemy zwiększyć `String` używając metody `push_str` do dołączenia wycinka łańcucha,
jak pokazano w Listingu 8-15.

<Listing number="8-15" caption="Dołączanie wycinka łańcucha do `String` używając metody `push_str`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-15/src/main.rs:here}}
```

</Listing>

Po tych dwóch liniach `s` będzie zawierać `foobar`. Metoda `push_str` przyjmuje
wycinek łańcucha, ponieważ niekoniecznie chcemy przejąć własność
parametru. Na przykład w kodzie w Listingu 8-16 chcemy móc użyć
`s2` po dołączeniu jego zawartości do `s1`.

<Listing number="8-16" caption="Używanie wycinka łańcucha po dołączeniu jego zawartości do `String`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-16/src/main.rs:here}}
```

</Listing>

Gdyby metoda `push_str` przejęła własność `s2`, nie moglibyśmy wypisać
jego wartości w ostatniej linii. Jednak ten kod działa, jak byśmy oczekiwali!

Metoda `push` przyjmuje pojedynczy znak jako parametr i dodaje go do
`String`. Listing 8-17 dodaje literę _l_ do `String` używając metody `push`.

<Listing number="8-17" caption="Dodawanie jednego znaku do wartości `String` używając `push`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-17/src/main.rs:here}}
```

</Listing>

W rezultacie `s` będzie zawierać `lol`.

<!-- Old headings. Do not remove or links may break. -->

<a id="concatenation-with-the--operator-or-the-format-macro"></a>

#### Konkatenacja za pomocą `+` lub `format!`

Często będziesz chciał połączyć dwa istniejące łańcuchy. Jednym ze sposobów jest użycie
operatora `+`, jak pokazano w Listingu 8-18.

<Listing number="8-18" caption="Używanie operatora `+` do połączenia dwóch wartości `String` w nową wartość `String`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-18/src/main.rs:here}}
```

</Listing>

Łańcuch `s3` będzie zawierać `Hello, world!`. Powód, dla którego `s1` nie jest już
poprawny po dodaniu, i powód, dla którego użyliśmy referencji do `s2`, ma związek
z sygnaturą metody, która jest wywoływana, gdy używamy operatora `+`.
Operator `+` używa metody `add`, której sygnatura wygląda mniej więcej tak:

```rust,ignore
fn add(self, s: &str) -> String {
```

W bibliotece standardowej zobaczysz `add` zdefiniowany używając generyków i typów
powiązanych. Tutaj podstawiliśmy konkretne typy, co się dzieje, gdy
wywołujemy tę metodę z wartościami `String`. Omówimy generyki w Rozdziale 10.
Ta sygnatura daje nam wskazówki, których potrzebujemy, aby zrozumieć trudne
fragmenty operatora `+`.

Po pierwsze, `s2` ma `&`, co oznacza, że dodajemy referencję drugiego
łańcucha do pierwszego łańcucha. Dzieje się tak z powodu parametru `s` w funkcji `add`:
Możemy dodać tylko wycinek łańcucha do `String`; nie możemy dodać dwóch
wartości `String` razem. Ale czekaj—typ `&s2` to `&String`, a nie `&str`,
jak określono w drugim parametrze `add`. Więc dlaczego Listing 8-18
się kompiluje?

Powodem, dla którego możemy użyć `&s2` w wywołaniu `add`, jest to, że kompilator
może przekształcić argument `&String` w `&str`. Gdy wywołujemy metodę `add`,
Rust używa koercji deref, która tutaj zamienia `&s2` w `&s2[..]`. Omówimy
koercję deref bardziej dogłębnie w Rozdziale 15. Ponieważ `add` nie przejmuje
własności parametru `s`, `s2` nadal będzie poprawnym `String` po tej
operacji.

Po drugie, możemy zobaczyć w sygnaturze, że `add` przejmuje własność `self`,
ponieważ `self` _nie_ ma `&`. To oznacza, że `s1` w Listingu 8-18 zostanie
przeniesiony do wywołania `add` i nie będzie już poprawny po tym. Więc chociaż
`let s3 = s1 + &s2;` wygląda, jakby skopiował oba łańcuchy i utworzył nowy,
ta instrukcja faktycznie przejmuje własność `s1`, dołącza kopię zawartości
`s2`, a następnie zwraca własność wyniku. Innymi słowy, wygląda,
jakby robiło wiele kopii, ale nie robi; implementacja jest bardziej
wydajna niż kopiowanie.

Jeśli musimy połączyć wiele łańcuchów, zachowanie operatora `+`
staje się nieporęczne:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-01-concat-multiple-strings/src/main.rs:here}}
```

W tym momencie `s` będzie `tic-tac-toe`. Ze wszystkimi znakami `+` i `"`
trudno zobaczyć, co się dzieje. Do łączenia łańcuchów w
bardziej skomplikowany sposób możemy zamiast tego użyć makra `format!`:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-02-format/src/main.rs:here}}
```

Ten kod również ustawia `s` na `tic-tac-toe`. Makro `format!` działa jak
`println!`, ale zamiast wypisywać wyjście na ekran, zwraca
`String` z zawartością. Wersja kodu używająca `format!` jest znacznie
łatwiejsza do odczytania, a kod wygenerowany przez makro `format!` używa referencji,
więc to wywołanie nie przejmuje własności żadnego ze swoich parametrów.

### Indeksowanie do łańcuchów

W wielu innych językach programowania dostęp do pojedynczych znaków w
łańcuchu przez odwoływanie się do nich przez indeks jest poprawną i powszechną operacją. Jednak
jeśli spróbujesz uzyskać dostęp do części `String` używając składni indeksowania w Rust,
otrzymasz błąd. Rozważ niepoprawny kod w Listingu 8-19.

<Listing number="8-19" caption="Próba użycia składni indeksowania z `String`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-19/src/main.rs:here}}
```

</Listing>

Ten kod spowoduje następujący błąd:

```console
{{#include ../listings/ch08-common-collections/listing-08-19/output.txt}}
```

Błąd opowiada historię: Łańcuchy Rusta nie wspierają indeksowania. Ale dlaczego nie? Aby
odpowiedzieć na to pytanie, musimy omówić, jak Rust przechowuje łańcuchy w pamięci.

#### Reprezentacja wewnętrzna

`String` jest opakowaniem wokół `Vec<u8>`. Przyjrzyjmy się niektórym z naszych poprawnie
zakodowanych przykładowych łańcuchów UTF-8 z Listingu 8-14. Po pierwsze, ten:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:spanish}}
```

W tym przypadku `len` będzie `4`, co oznacza, że wektor przechowujący łańcuch
`"Hola"` ma 4 bajty długości. Każda z tych liter zajmuje 1 bajt, gdy jest zakodowana w
UTF-8. Następna linia może jednak cię zaskoczyć (zauważ, że ten łańcuch
zaczyna się od wielkiej litery cyrylicy _Ze_, a nie od liczby 3):

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:russian}}
```

Gdybyś został zapytany, jak długi jest łańcuch, mógłbyś powiedzieć 12. W rzeczywistości odpowiedź
Rusta to 24: To liczba bajtów potrzebna do zakodowania "Здравствуйте" w
UTF-8, ponieważ każda wartość skalarna Unicode w tym łańcuchu zajmuje 2 bajty
pamięci. Dlatego indeks do bajtów łańcucha nie zawsze będzie korelował
z poprawną wartością skalarną Unicode. Aby to zademonstrować, rozważ ten niepoprawny kod
Rusta:

```rust,ignore,does_not_compile
let hello = "Здравствуйте";
let answer = &hello[0];
```

Już wiesz, że `answer` nie będzie `З`, pierwszą literą. Gdy zakodowana
w UTF-8, pierwszy bajt `З` to `208`, a drugi to `151`, więc wydawałoby się,
że `answer` powinien faktycznie być `208`, ale `208` nie jest poprawnym znakiem
sam w sobie. Zwrócenie `208` prawdopodobnie nie jest tym, czego użytkownik chciałby, gdyby zapytał
o pierwszą literę tego łańcucha; jednak to są jedyne dane, które Rust
ma pod indeksem bajtu 0. Użytkownicy generalnie nie chcą zwróconej wartości bajtu, nawet
jeśli łańcuch zawiera tylko litery łacińskie: Gdyby `&"hi"[0]` był poprawnym kodem, który
zwracał wartość bajtu, zwróciłby `104`, a nie `h`.

Odpowiedź jest więc taka, że aby uniknąć zwrócenia nieoczekiwanej wartości i spowodowania
błędów, które mogłyby nie zostać odkryte natychmiast, Rust w ogóle nie kompiluje tego kodu
i zapobiega nieporozumieniom wcześnie w procesie rozwoju.

<!-- Old headings. Do not remove or links may break. -->

<a id="bytes-and-scalar-values-and-grapheme-clusters-oh-my"></a>

#### Bajty, wartości skalarne i klastry grafemów

Innym punktem dotyczącym UTF-8 jest to, że faktycznie są trzy istotne sposoby
patrzenia na łańcuchy z perspektywy Rusta: jako bajty, wartości skalarne i klastry
grafemów (najbliższa rzecz temu, co nazwalibyśmy _literami_).

Jeśli spojrzymy na słowo hindi "नमस्ते" napisane w piśmie Devanagari, jest
przechowywane jako wektor wartości `u8`, który wygląda tak:

```text
[224, 164, 168, 224, 164, 174, 224, 164, 184, 224, 165, 141, 224, 164, 164,
224, 165, 135]
```

To 18 bajtów i tak komputery ostatecznie przechowują te dane. Jeśli spojrzymy na
nie jako wartości skalarne Unicode, którymi jest typ `char` Rusta, te
bajty wyglądają tak:

```text
['न', 'म', 'स', '्', 'त', 'े']
```

Jest tutaj sześć wartości `char`, ale czwarta i szósta nie są literami:
Są to znaki diakrytyczne, które nie mają sensu same w sobie. Na koniec, jeśli spojrzymy na
nie jako klastry grafemów, otrzymalibyśmy to, co osoba nazwałaby czterema literami,
które tworzą słowo hindi:

```text
["न", "म", "स्", "ते"]
```

Rust zapewnia różne sposoby interpretacji surowych danych łańcucha, które komputery
przechowują, aby każdy program mógł wybrać interpretację, której potrzebuje, bez względu na
to, w jakim języku ludzkim są dane.

Ostatnim powodem, dla którego Rust nie pozwala nam indeksować do `String`, aby uzyskać
znak, jest to, że operacje indeksowania oczekuje się, że zawsze zajmą stały czas
(O(1)). Ale nie jest możliwe zagwarantowanie tej wydajności z `String`,
ponieważ Rust musiałby przejść przez zawartość od początku do
indeksu, aby określić, ile było poprawnych znaków.

### Wycinanie łańcuchów

Indeksowanie do łańcucha jest często złym pomysłem, ponieważ nie jest jasne, jaki powinien być
typ zwracany operacji indeksowania łańcucha: wartość bajtu,
znak, klaster grafemów czy wycinek łańcucha. Jeśli naprawdę musisz użyć
indeksów do utworzenia wycinków łańcuchów, dlatego Rust prosi cię, abyś był bardziej konkretny.

Zamiast indeksowania używając `[]` z pojedynczą liczbą, możesz użyć `[]` z
zakresem, aby utworzyć wycinek łańcucha zawierający konkretne bajty:

```rust
let hello = "Здравствуйте";

let s = &hello[0..4];
```

Tutaj `s` będzie `&str`, który zawiera pierwsze 4 bajty łańcucha.
Wcześniej wspomnieliśmy, że każdy z tych znaków miał 2 bajty, co oznacza,
że `s` będzie `Зд`.

Gdybyśmy spróbowali wyciąć tylko część bajtów znaku za pomocą czegoś takiego jak
`&hello[0..1]`, Rust wywołałby panikę w czasie wykonania w ten sam sposób, jak gdyby niepoprawny
indeks był dostępny w wektorze:

```console
{{#include ../listings/ch08-common-collections/output-only-01-not-char-boundary/output.txt}}
```

Powinieneś zachować ostrożność podczas tworzenia wycinków łańcuchów z zakresami, ponieważ
może to spowodować awarię twojego programu.

<!-- Old headings. Do not remove or links may break. -->

<a id="methods-for-iterating-over-strings"></a>

### Iterowanie po łańcuchach

Najlepszym sposobem operowania na fragmentach łańcuchów jest bycie jawnym co do tego, czy
chcesz znaków, czy bajtów. Dla pojedynczych wartości skalarnych Unicode użyj
metody `chars`. Wywołanie `chars` na "Зд" rozdziela i zwraca dwie wartości
typu `char`, a możesz iterować po wyniku, aby uzyskać dostęp do każdego elementu:

```rust
for c in "Зд".chars() {
    println!("{c}");
}
```

Ten kod wypisze następujące:

```text
З
д
```

Alternatywnie metoda `bytes` zwraca każdy surowy bajt, co może być
odpowiednie dla twojej domeny:

```rust
for b in "Зд".bytes() {
    println!("{b}");
}
```

Ten kod wypisze 4 bajty, które tworzą ten łańcuch:

```text
208
151
208
180
```

Ale pamiętaj, że poprawne wartości skalarne Unicode mogą składać się z więcej
niż 1 bajtu.

Uzyskiwanie klastrów grafemów z łańcuchów, jak w przypadku pisma Devanagari, jest
złożone, więc ta funkcjonalność nie jest zapewniana przez bibliotekę standardową. Crate'y
są dostępne na [crates.io](https://crates.io/)<!-- ignore -->, jeśli to jest
funkcjonalność, której potrzebujesz.

<!-- Old headings. Do not remove or links may break. -->

<a id="strings-are-not-so-simple"></a>

### Obsługa złożoności łańcuchów

Podsumowując, łańcuchy są skomplikowane. Różne języki programowania podejmują
różne decyzje o tym, jak przedstawić tę złożoność programiście. Rust
wybrał, aby poprawna obsługa danych `String` była domyślnym zachowaniem
dla wszystkich programów Rust, co oznacza, że programiści muszą włożyć więcej myśli w
obsługę danych UTF-8 z góry. Ten kompromis eksponuje więcej złożoności
łańcuchów niż jest widoczne w innych językach programowania, ale zapobiega
konieczności obsługi błędów związanych ze znakami nie-ASCII później w twoim
cyklu życia rozwoju.

Dobra wiadomość jest taka, że biblioteka standardowa oferuje wiele funkcjonalności zbudowanych
na typach `String` i `&str`, aby pomóc poprawnie obsłużyć te złożone sytuacje.
Upewnij się, że sprawdzisz dokumentację dla użytecznych metod, takich jak
`contains` do wyszukiwania w łańcuchu i `replace` do zastępowania części
łańcucha innym łańcuchem.

Przejdźmy do czegoś trochę mniej złożonego: map haszujących!
