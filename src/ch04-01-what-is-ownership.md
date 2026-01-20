## Czym jest własność?

_Własność_ to zestaw zasad, które regulują, jak program Rust zarządza pamięcią.
Wszystkie programy muszą zarządzać sposobem, w jaki używają pamięci komputera podczas działania.
Niektóre języki mają garbage collection, który regularnie szuka nieużywanej już
pamięci podczas działania programu; w innych językach programista musi jawnie
alokować i zwalniać pamięć. Rust używa trzeciego podejścia: Pamięć jest zarządzana
przez system własności z zestawem zasad, które kompilator sprawdza. Jeśli
którakolwiek z zasad jest naruszona, program się nie skompiluje. Żadna z cech
własności nie spowolni twojego programu podczas jego działania.

Ponieważ własność jest nową koncepcją dla wielu programistów, wymaga trochę czasu,
aby się do niej przyzwyczaić. Dobra wiadomość jest taka, że im bardziej doświadczony staniesz się z Rust
i zasadami systemu własności, tym łatwiej będzie ci naturalnie
rozwijać kod, który jest bezpieczny i wydajny. Trzymaj się tego!

Gdy zrozumiesz własność, będziesz miał solidne podstawy do zrozumienia
cech, które czynią Rust unikalnym. W tym rozdziale nauczysz się własności przez
pracę nad kilkoma przykładami, które skupiają się na bardzo powszechnej strukturze danych:
łańcuchach.

> ### Stos i sterta
>
> Wiele języków programowania nie wymaga od ciebie myślenia o stosie i
> stercie zbyt często. Ale w języku programowania systemowego, takim jak Rust, to, czy
> wartość jest na stosie, czy na stercie, wpływa na to, jak język się zachowuje i dlaczego
> musisz podejmować pewne decyzje. Części własności będą opisane w
> odniesieniu do stosu i sterty później w tym rozdziale, więc oto krótkie
> wyjaśnienie w przygotowaniu.
>
> Zarówno stos, jak i sterta są częściami pamięci dostępnymi dla twojego kodu do użycia
> w czasie wykonania, ale są zorganizowane w różny sposób. Stos przechowuje
> wartości w kolejności, w jakiej je otrzymuje, i usuwa wartości w odwrotnej
> kolejności. Jest to określane jako _ostatni wchodzi, pierwszy wychodzi (LIFO)_. Pomyśl o stosie
> talerzy: Gdy dodajesz więcej talerzy, kładziesz je na wierzchu stosu, a gdy
> potrzebujesz talerza, bierzesz jeden z wierzchu. Dodawanie lub usuwanie talerzy ze
> środka lub dołu nie działałoby tak dobrze! Dodawanie danych nazywa się _odkładaniem
> na stos_, a usuwanie danych nazywa się _zdejmowaniem ze stosu_. Wszystkie
> dane przechowywane na stosie muszą mieć znany, stały rozmiar. Dane o nieznanym
> rozmiarze w czasie kompilacji lub rozmiarze, który może się zmienić, muszą być przechowywane na stercie
> zamiast tego.
>
> Sterta jest mniej zorganizowana: Gdy umieszczasz dane na stercie, żądasz
> określonej ilości miejsca. Alokator pamięci znajduje puste miejsce na stercie,
> które jest wystarczająco duże, oznacza je jako używane i zwraca _wskaźnik_, który
> jest adresem tej lokalizacji. Ten proces nazywa się _alokowaniem na
> stercie_ i jest czasami skracany do po prostu _alokowania_ (odkładanie wartości na
> stos nie jest uważane za alokowanie). Ponieważ wskaźnik do sterty ma
> znany, stały rozmiar, możesz przechowywać wskaźnik na stosie, ale gdy chcesz
> rzeczywiste dane, musisz podążyć za wskaźnikiem. Pomyśl o siadaniu w
> restauracji. Gdy wchodzisz, podajesz liczbę osób w twojej grupie, a
> gospodarz znajduje pusty stolik, który pasuje do wszystkich, i prowadzi cię tam. Jeśli
> ktoś z twojej grupy przychodzi późno, może zapytać, gdzie zostaliście posadzeni, aby
> cię znaleźć.
>
> Odkładanie na stos jest szybsze niż alokowanie na stercie, ponieważ
> alokator nigdy nie musi szukać miejsca do przechowania nowych danych; ta lokalizacja jest
> zawsze na wierzchu stosu. Porównawczo, alokowanie miejsca na stercie
> wymaga więcej pracy, ponieważ alokator musi najpierw znaleźć wystarczająco duże miejsce,
> aby pomieścić dane, a następnie wykonać księgowość, aby przygotować się na następną
> alokację.
>
> Dostęp do danych na stercie jest generalnie wolniejszy niż dostęp do danych na
> stosie, ponieważ musisz podążyć za wskaźnikiem, aby tam dotrzeć. Współczesne
> procesory są szybsze, jeśli skaczą mniej w pamięci. Kontynuując
> analogię, rozważ kelnera w restauracji przyjmującego zamówienia z wielu stolików.
> Najbardziej wydajne jest zebranie wszystkich zamówień przy jednym stoliku przed przejściem do
> następnego stolika. Przyjęcie zamówienia ze stolika A, następnie zamówienia ze stolika B,
> następnie jednego z A ponownie, a następnie jednego z B ponownie byłoby znacznie wolniejszym
> procesem. Podobnie procesor może zazwyczaj lepiej wykonywać swoją pracę, jeśli
> pracuje na danych, które są blisko innych danych (jak to jest na stosie), a nie
> dalej (jak to może być na stercie).
>
> Gdy twój kod wywołuje funkcję, wartości przekazane do funkcji
> (w tym, potencjalnie, wskaźniki do danych na stercie) i lokalne zmienne funkcji
> są odkładane na stos. Gdy funkcja się kończy, te
> wartości są zdejmowane ze stosu.
>
> Śledzenie, które części kodu używają jakich danych na stercie,
> minimalizowanie ilości zduplikowanych danych na stercie i czyszczenie nieużywanych
> danych na stercie, aby nie zabrakło miejsca, to wszystko problemy, które
> własność rozwiązuje. Gdy zrozumiesz własność, nie będziesz musiał myśleć
> o stosie i stercie zbyt często. Ale wiedza, że głównym celem
> własności jest zarządzanie danymi na stercie, może pomóc wyjaśnić, dlaczego działa tak, jak
> działa.

### Zasady własności

Najpierw przyjrzyjmy się zasadom własności. Pamiętaj o tych zasadach, gdy
pracujemy nad przykładami, które je ilustrują:

- Każda wartość w Rust ma _właściciela_.
- Może być tylko jeden właściciel w danym czasie.
- Gdy właściciel wychodzi poza zakres, wartość zostanie usunięta.

### Zakres zmiennej

Teraz, gdy jesteśmy poza podstawową składnią Rusta, nie będziemy uwzględniać całego kodu `fn main() {`
w przykładach, więc jeśli śledzisz, upewnij się, że umieścisz
następujące przykłady wewnątrz funkcji `main` ręcznie. W rezultacie nasze przykłady
będą trochę bardziej zwięzłe, pozwalając nam skupić się na rzeczywistych szczegółach, a nie
na kodzie szablonowym.

Jako pierwszy przykład własności przyjrzymy się zakresowi niektórych zmiennych.
_Zakres_ to zasięg w programie, dla którego element jest poprawny. Weź
następującą zmienną:

```rust
let s = "hello";
```

Zmienna `s` odnosi się do literału łańcuchowego, gdzie wartość łańcucha jest
zakodowana na stałe w tekście naszego programu. Zmienna jest poprawna od punktu, w
którym jest zadeklarowana, do końca bieżącego zakresu. Listing 4-1 pokazuje
program z komentarzami adnotującymi, gdzie zmienna `s` byłaby poprawna.

<Listing number="4-1" caption="Zmienna i zakres, w którym jest poprawna">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-01/src/main.rs:here}}
```

</Listing>

Innymi słowy, są tutaj dwa ważne punkty w czasie:

- Gdy `s` _wchodzi_ w zakres, jest poprawna.
- Pozostaje poprawna, dopóki nie _wyjdzie_ poza zakres.

W tym momencie związek między zakresami a tym, kiedy zmienne są poprawne, jest
podobny do tego w innych językach programowania. Teraz zbudujemy na tej
wiedzy, wprowadzając typ `String`.

### Typ `String`

Aby zilustrować zasady własności, potrzebujemy typu danych, który jest bardziej złożony
niż te, które omówiliśmy w sekcji ["Typy danych"][data-types]<!-- ignore -->
Rozdziału 3. Typy omówione wcześniej mają znany rozmiar, mogą być przechowywane
na stosie i zdejmowane ze stosu, gdy ich zakres się kończy, i mogą być
szybko i trywialnie kopiowane, aby stworzyć nową, niezależną instancję, jeśli inna
część kodu musi użyć tej samej wartości w innym zakresie. Ale chcemy
przyjrzeć się danym, które są przechowywane na stercie, i zbadać, jak Rust wie, kiedy
wyczyścić te dane, a typ `String` jest świetnym przykładem.

Skoncentrujemy się na częściach `String`, które odnoszą się do własności. Te
aspekty dotyczą również innych złożonych typów danych, niezależnie od tego, czy są dostarczone przez
bibliotekę standardową, czy stworzone przez ciebie. Omówimy aspekty `String` niezwiązane z własnością
w [Rozdziale 8][ch8]<!-- ignore -->.

Widzieliśmy już literały łańcuchowe, gdzie wartość łańcucha jest zakodowana na stałe w naszym
programie. Literały łańcuchowe są wygodne, ale nie są odpowiednie dla każdej
sytuacji, w której możemy chcieć użyć tekstu. Jednym z powodów jest to, że są
niemutowalne. Innym jest to, że nie każda wartość łańcucha może być znana, gdy piszemy
nasz kod: Na przykład, co jeśli chcemy wziąć dane wejściowe użytkownika i je przechować? To
dla tych sytuacji Rust ma typ `String`. Ten typ zarządza
danymi alokowanymi na stercie i jako taki jest w stanie przechować ilość tekstu, która
jest nam nieznana w czasie kompilacji. Możesz stworzyć `String` z literału
łańcuchowego używając funkcji `from`, tak:

```rust
let s = String::from("hello");
```

Operator podwójnego dwukropka `::` pozwala nam przestrzennie nazwać tę konkretną funkcję `from`
pod typem `String`, zamiast używać jakiejś nazwy, takiej jak
`string_from`. Omówimy tę składnię więcej w sekcji ["Metody"][methods]<!--
ignore --> Rozdziału 5 i gdy będziemy rozmawiać o przestrzeniach nazw z
modułami w ["Ścieżki do odwoływania się do elementu w drzewie modułów"][paths-module-tree]<!-- ignore --> w Rozdziale 7.

Ten rodzaj łańcucha _może_ być mutowany:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-01-can-mutate-string/src/main.rs:here}}
```

Więc jaka jest tutaj różnica? Dlaczego `String` może być mutowany, ale literały
nie mogą? Różnica polega na tym, jak te dwa typy radzą sobie z pamięcią.

### Pamięć i alokacja

W przypadku literału łańcuchowego znamy zawartość w czasie kompilacji, więc
tekst jest zakodowany bezpośrednio w końcowym pliku wykonywalnym. Dlatego literały łańcuchowe
są szybkie i wydajne. Ale te właściwości wynikają tylko z
niemutowalności literału łańcuchowego. Niestety, nie możemy umieścić bloku pamięci w
pliku binarnym dla każdego fragmentu tekstu, którego rozmiar jest nieznany w czasie kompilacji i którego
rozmiar może się zmienić podczas działania programu.

Z typem `String`, aby wspierać mutowalny, rosnący fragment tekstu,
musimy alokować ilość pamięci na stercie, nieznaną w czasie kompilacji,
aby przechować zawartość. To oznacza:

- Pamięć musi być żądana od alokatora pamięci w czasie wykonania.
- Potrzebujemy sposobu zwrócenia tej pamięci do alokatora, gdy skończymy z
  naszym `String`.

Ta pierwsza część jest wykonywana przez nas: Gdy wywołujemy `String::from`, jego implementacja
żąda potrzebnej pamięci. To jest dość uniwersalne w językach
programowania.

Jednak druga część jest inna. W językach z _garbage collectorem
(GC)_, GC śledzi i czyści pamięć, która nie jest już używana,
i nie musimy o tym myśleć. W większości języków bez GC
naszym obowiązkiem jest zidentyfikowanie, kiedy pamięć nie jest już używana, i
wywołanie kodu, aby jawnie ją zwolnić, tak jak zrobiliśmy, aby ją zażądać. Robienie tego
poprawnie było historycznie trudnym problemem programistycznym. Jeśli zapomnimy,
zmarnujemy pamięć. Jeśli zrobimy to zbyt wcześnie, będziemy mieli niepoprawną zmienną. Jeśli
zrobimy to dwa razy, to też jest błąd. Musimy sparować dokładnie jeden `allocate` z
dokładnie jednym `free`.

Rust idzie inną drogą: Pamięć jest automatycznie zwracana, gdy
zmienna, która ją posiada, wychodzi poza zakres. Oto wersja naszego przykładu zakresu
z Listingu 4-1 używająca `String` zamiast literału łańcuchowego:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-02-string-scope/src/main.rs:here}}
```

Jest naturalny punkt, w którym możemy zwrócić pamięć, której potrzebuje nasz `String`,
do alokatora: gdy `s` wychodzi poza zakres. Gdy zmienna wychodzi poza
zakres, Rust wywołuje dla nas specjalną funkcję. Ta funkcja nazywa się
[`drop`][drop]<!-- ignore -->, i to tam autor `String` może umieścić
kod do zwrócenia pamięci. Rust wywołuje `drop` automatycznie przy zamykającym
nawiasie klamrowym.

> Uwaga: W C++ ten wzorzec dealokacji zasobów na końcu czasu życia elementu
> jest czasami nazywany _Resource Acquisition Is Initialization (RAII)_.
> Funkcja `drop` w Rust będzie ci znana, jeśli używałeś wzorców RAII.

Ten wzorzec ma głęboki wpływ na sposób, w jaki kod Rusta jest pisany. Może wydawać się
prosty teraz, ale zachowanie kodu może być nieoczekiwane w bardziej
skomplikowanych sytuacjach, gdy chcemy, aby wiele zmiennych używało danych,
które alokowaliśmy na stercie. Zbadajmy teraz niektóre z tych sytuacji.

<!-- Old headings. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-move"></a>

#### Zmienne i dane wchodzące w interakcję przez przeniesienie

Wiele zmiennych może wchodzić w interakcję z tymi samymi danymi na różne sposoby w Rust.
Listing 4-2 pokazuje przykład używający liczby całkowitej.

<Listing number="4-2" caption="Przypisywanie wartości całkowitej zmiennej `x` do `y`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-02/src/main.rs:here}}
```

</Listing>

Możemy prawdopodobnie zgadnąć, co to robi: "Zwiąż wartość `5` z `x`; następnie zrób
kopię wartości w `x` i zwiąż ją z `y`." Mamy teraz dwie zmienne, `x`
i `y`, i obie równają się `5`. To jest rzeczywiście to, co się dzieje, ponieważ liczby całkowite
są prostymi wartościami o znanym, stałym rozmiarze, i te dwie wartości `5` są odkładane
na stos.

Teraz przyjrzyjmy się wersji `String`:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-03-string-move/src/main.rs:here}}
```

To wygląda bardzo podobnie, więc możemy założyć, że sposób, w jaki to działa, byłby taki
sam: To znaczy, druga linia zrobiłaby kopię wartości w `s1` i związałaby
ją z `s2`. Ale to nie jest dokładnie to, co się dzieje.

Spójrz na Rysunek 4-1, aby zobaczyć, co dzieje się z `String` pod
spodem. `String` składa się z trzech części, pokazanych po lewej: wskaźnika do
pamięci, która przechowuje zawartość łańcucha, długości i pojemności.
Ta grupa danych jest przechowywana na stosie. Po prawej jest pamięć na
stercie, która przechowuje zawartość.

<img alt="Dwie tabele: pierwsza tabela zawiera reprezentację s1 na
stosie, składającą się z jej długości (5), pojemności (5) i wskaźnika do pierwszej
wartości w drugiej tabeli. Druga tabela zawiera reprezentację
danych łańcucha na stercie, bajt po bajcie." src="img/trpl04-01.svg" class="center"
style="width: 50%;" />

<span class="caption">Rysunek 4-1: Reprezentacja w pamięci `String`
przechowującego wartość `"hello"` związaną z `s1`</span>

Długość to ile pamięci, w bajtach, zawartość `String` obecnie
używa. Pojemność to całkowita ilość pamięci, w bajtach, którą
`String` otrzymał od alokatora. Różnica między długością a
pojemnością ma znaczenie, ale nie w tym kontekście, więc na razie można zignorować
pojemność.

Gdy przypisujemy `s1` do `s2`, dane `String` są kopiowane, co oznacza, że kopiujemy
wskaźnik, długość i pojemność, które są na stosie. Nie kopiujemy
danych na stercie, do których odnosi się wskaźnik. Innymi słowy, reprezentacja danych
w pamięci wygląda jak Rysunek 4-2.

<img alt="Trzy tabele: tabele s1 i s2 reprezentujące te łańcuchy na
stosie, odpowiednio, i obie wskazujące na te same dane łańcucha na stercie."
src="img/trpl04-02.svg" class="center" style="width: 50%;" />

<span class="caption">Rysunek 4-2: Reprezentacja w pamięci zmiennej
`s2`, która ma kopię wskaźnika, długości i pojemności `s1`</span>

Reprezentacja _nie_ wygląda jak Rysunek 4-3, który pokazuje, jak pamięć wyglądałaby,
gdyby Rust zamiast tego skopiował również dane sterty. Gdyby Rust to zrobił,
operacja `s2 = s1` mogłaby być bardzo kosztowna pod względem wydajności czasu wykonania, jeśli
dane na stercie byłyby duże.

<img alt="Cztery tabele: dwie tabele reprezentujące dane stosu dla s1 i s2,
i każda wskazuje na własną kopię danych łańcucha na stercie."
src="img/trpl04-03.svg" class="center" style="width: 50%;" />

<span class="caption">Rysunek 4-3: Inna możliwość tego, co `s2 = s1` mogłoby
zrobić, gdyby Rust skopiował również dane sterty</span>

Wcześniej powiedzieliśmy, że gdy zmienna wychodzi poza zakres, Rust automatycznie
wywołuje funkcję `drop` i czyści pamięć sterty dla tej zmiennej. Ale
Rysunek 4-2 pokazuje oba wskaźniki danych wskazujące na tę samą lokalizację. To jest
problem: Gdy `s2` i `s1` wychodzą poza zakres, oba spróbują zwolnić tę
samą pamięć. Jest to znane jako błąd _podwójnego zwolnienia_ i jest jednym z błędów
bezpieczeństwa pamięci, o których wspomnieliśmy wcześniej. Zwalnianie pamięci dwa razy może prowadzić do
korupcji pamięci, co może potencjalnie prowadzić do luk w bezpieczeństwie.

Aby zapewnić bezpieczeństwo pamięci, po linii `let s2 = s1;`, Rust uważa `s1` za
już niepoprawne. Dlatego Rust nie musi niczego zwalniać, gdy `s1` wychodzi
poza zakres. Sprawdź, co się dzieje, gdy próbujesz użyć `s1` po utworzeniu `s2`;
to nie zadziała:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/src/main.rs:here}}
```

Otrzymasz błąd taki jak ten, ponieważ Rust zapobiega używaniu
unieważnionej referencji:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/output.txt}}
```

Jeśli słyszałeś terminy _płytka kopia_ i _głęboka kopia_ podczas pracy z
innymi językami, koncepcja kopiowania wskaźnika, długości i pojemności
bez kopiowania danych prawdopodobnie brzmi jak tworzenie płytkiej kopii. Ale
ponieważ Rust również unieważnia pierwszą zmienną, zamiast być nazywaną
płytką kopią, jest to znane jako _przeniesienie_. W tym przykładzie powiedzielibyśmy, że `s1`
został _przeniesiony_ do `s2`. Więc to, co faktycznie się dzieje, jest pokazane na Rysunku 4-4.

<img alt="Trzy tabele: tabele s1 i s2 reprezentujące te łańcuchy na
stosie, odpowiednio, i obie wskazujące na te same dane łańcucha na stercie.
Tabela s1 jest wyszarzona, ponieważ s1 nie jest już poprawne; tylko s2 może być użyte do
dostępu do danych sterty." src="img/trpl04-04.svg" class="center" style="width:
50%;" />

<span class="caption">Rysunek 4-4: Reprezentacja w pamięci po tym, jak `s1` zostało
unieważnione</span>

To rozwiązuje nasz problem! Tylko z `s2` poprawnym, gdy wychodzi poza zakres,
samo zwolni pamięć i skończyliśmy.

Dodatkowo jest wybór projektowy, który jest implikowany przez to: Rust nigdy nie
stworzy automatycznie "głębokich" kopii twoich danych. Dlatego każde _automatyczne_
kopiowanie można założyć, że jest niekosztowne pod względem wydajności czasu wykonania.

#### Zakres i przypisanie

Odwrotność tego jest prawdziwa dla relacji między zakresem, własnością i
pamięcią zwalnianą przez funkcję `drop`. Gdy przypisujesz całkowicie
nową wartość do istniejącej zmiennej, Rust wywoła `drop` i zwolni pamięć oryginalnej
wartości natychmiast. Rozważ ten kod, na przykład:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04b-replacement-drop/src/main.rs:here}}
```

Początkowo deklarujemy zmienną `s` i wiążemy ją z `String` o wartości
`"hello"`. Następnie natychmiast tworzymy nowy `String` o wartości `"ahoy"`
i przypisujemy go do `s`. W tym momencie nic nie odnosi się do oryginalnej wartości
na stercie w ogóle. Rysunek 4-5 ilustruje dane stosu i sterty teraz:

<img alt="Jedna tabela reprezentująca wartość łańcucha na stosie, wskazująca na
drugi fragment danych łańcucha (ahoy) na stercie, z oryginalnymi danymi łańcucha
(hello) wyszarzonymi, ponieważ nie można już do nich uzyskać dostępu."
src="img/trpl04-05.svg" class="center" style="width: 50%;" />

<span class="caption">Rysunek 4-5: Reprezentacja w pamięci po tym, jak początkowa
wartość została zastąpiona w całości</span>

Oryginalny łańcuch natychmiast wychodzi poza zakres. Rust uruchomi funkcję `drop`
na nim i jego pamięć zostanie zwolniona od razu. Gdy wypisujemy wartość
na końcu, będzie to `"ahoy, world!"`.

<!-- Old headings. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-clone"></a>

#### Zmienne i dane wchodzące w interakcję przez klonowanie

Jeśli _chcemy_ głęboko skopiować dane sterty `String`, nie tylko
dane stosu, możemy użyć powszechnej metody o nazwie `clone`. Omówimy składnię
metod w Rozdziale 5, ale ponieważ metody są powszechną cechą w wielu
językach programowania, prawdopodobnie widziałeś je wcześniej.

Oto przykład metody `clone` w akcji:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-05-clone/src/main.rs:here}}
```

To działa dobrze i jawnie produkuje zachowanie pokazane na Rysunku 4-3,
gdzie dane sterty _są_ kopiowane.

Gdy widzisz wywołanie `clone`, wiesz, że jakiś arbitralny kod jest
wykonywany i że kod może być kosztowny. To jest wizualny wskaźnik, że coś
innego się dzieje.

#### Dane tylko na stosie: Copy

Jest jeszcze jedna zmarszczka, o której nie rozmawialiśmy. Ten kod używający
liczb całkowitych—część którego została pokazana w Listingu 4-2—działa i jest poprawny:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-06-copy/src/main.rs:here}}
```

Ale ten kod wydaje się przeczyć temu, czego się właśnie nauczyliśmy: Nie mamy wywołania
`clone`, ale `x` jest nadal poprawne i nie zostało przeniesione do `y`.

Powodem jest to, że typy takie jak liczby całkowite, które mają znany rozmiar w czasie
kompilacji, są przechowywane całkowicie na stosie, więc kopie rzeczywistych wartości są szybkie
do zrobienia. To oznacza, że nie ma powodu, abyśmy chcieli zapobiec `x` przed byciem
poprawnym po utworzeniu zmiennej `y`. Innymi słowy, nie ma różnicy
między głębokim a płytkim kopiowaniem tutaj, więc wywołanie `clone` nie zrobiłoby niczego
innego niż zwykłe płytkie kopiowanie, i możemy to pominąć.

Rust ma specjalną adnotację o nazwie trait `Copy`, którą możemy umieścić na
typach, które są przechowywane na stosie, jak liczby całkowite (będziemy rozmawiać więcej o
traitach w [Rozdziale 10][traits]<!-- ignore -->). Jeśli typ implementuje trait
`Copy`, zmienne, które go używają, nie są przenoszone, ale raczej są trywialnie kopiowane,
czyniąc je nadal poprawnymi po przypisaniu do innej zmiennej.

Rust nie pozwoli nam adnotować typu za pomocą `Copy`, jeśli typ lub którakolwiek z jego części
zaimplementowała trait `Drop`. Jeśli typ potrzebuje czegoś specjalnego, aby się stało,
gdy wartość wychodzi poza zakres, i dodamy adnotację `Copy` do tego typu,
otrzymamy błąd czasu kompilacji. Aby dowiedzieć się, jak dodać adnotację `Copy`
do twojego typu, aby zaimplementować trait, zobacz ["Traity pochodne"][derivable-traits]<!-- ignore --> w Dodatku C.

Więc jakie typy implementują trait `Copy`? Możesz sprawdzić dokumentację dla
danego typu, aby być pewnym, ale jako ogólna zasada, każda grupa prostych wartości skalarnych
może implementować `Copy`, a nic, co wymaga alokacji lub jest jakąś
formą zasobu, nie może implementować `Copy`. Oto niektóre z typów, które
implementują `Copy`:

- Wszystkie typy całkowite, takie jak `u32`.
- Typ logiczny, `bool`, z wartościami `true` i `false`.
- Wszystkie typy zmiennoprzecinkowe, takie jak `f64`.
- Typ znakowy, `char`.
- Krotki, jeśli zawierają tylko typy, które również implementują `Copy`. Na przykład
  `(i32, i32)` implementuje `Copy`, ale `(i32, String)` nie.

### Własność i funkcje

Mechanika przekazywania wartości do funkcji jest podobna do tej, gdy
przypisywanie wartości do zmiennej. Przekazywanie zmiennej do funkcji przeniesie lub
skopiuje, tak jak robi to przypisanie. Listing 4-3 ma przykład z kilkoma adnotacjami
pokazującymi, gdzie zmienne wchodzą i wychodzą z zakresu.

<Listing number="4-3" file-name="src/main.rs" caption="Funkcje z własnością i zakresem adnotowanym">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-03/src/main.rs}}
```

</Listing>

Gdybyśmy spróbowali użyć `s` po wywołaniu `takes_ownership`, Rust wyrzuciłby
błąd czasu kompilacji. Te statyczne sprawdzenia chronią nas przed błędami. Spróbuj dodać
kod do `main`, który używa `s` i `x`, aby zobaczyć, gdzie możesz ich użyć i gdzie
zasady własności uniemożliwiają ci to.

### Wartości zwracane i zakres

Zwracanie wartości może również przenosić własność. Listing 4-4 pokazuje przykład
funkcji, która zwraca jakąś wartość, z podobnymi adnotacjami jak te w Listingu
4-3.

<Listing number="4-4" file-name="src/main.rs" caption="Przenoszenie własności wartości zwracanych">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-04/src/main.rs}}
```

</Listing>

Własność zmiennej podąża za tym samym wzorcem za każdym razem: Przypisywanie
wartości do innej zmiennej przenosi ją. Gdy zmienna, która zawiera dane na
stercie, wychodzi poza zakres, wartość zostanie wyczyszczona przez `drop`, chyba że własność
danych została przeniesiona do innej zmiennej.

Chociaż to działa, przejmowanie własności, a następnie zwracanie własności z każdą
funkcją jest trochę żmudne. Co jeśli chcemy pozwolić funkcji użyć wartości, ale
nie przejmować własności? Jest dość irytujące, że wszystko, co przekazujemy, również musi
być przekazane z powrotem, jeśli chcemy użyć tego ponownie, oprócz wszelkich danych wynikających
z ciała funkcji, które możemy chcieć również zwrócić.

Rust pozwala nam zwracać wiele wartości używając krotki, jak pokazano w Listingu 4-5.

<Listing number="4-5" file-name="src/main.rs" caption="Zwracanie własności parametrów">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-05/src/main.rs}}
```

</Listing>

Ale to jest zbyt dużo ceremonii i dużo pracy dla koncepcji, która powinna być
powszechna. Na szczęście dla nas Rust ma funkcję do używania wartości bez
przenoszenia własności: referencje.

[data-types]: ch03-02-data-types.html#data-types
[ch8]: ch08-02-strings.html
[traits]: ch10-02-traits.html
[derivable-traits]: appendix-03-derivable-traits.html
[methods]: ch05-03-method-syntax.html#methods
[paths-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
[drop]: ../std/ops/trait.Drop.html#tymethod.drop
