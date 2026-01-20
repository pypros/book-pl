## Unsafe Rust

Cały kod, który omówiliśmy do tej pory, miał gwarancje bezpieczeństwa pamięci
Rusta wymuszane w czasie kompilacji. Jednak Rust ma drugi język ukryty w
środku, który nie wymusza tych gwarancji bezpieczeństwa pamięci: nazywa się
_unsafe Rust_ i działa tak jak zwykły Rust, ale daje nam dodatkowe supermoce.

Unsafe Rust istnieje, ponieważ z natury analiza statyczna jest konserwatywna.
Gdy kompilator próbuje określić, czy kod przestrzega gwarancji, lepiej jest dla
niego odrzucić niektóre prawidłowe programy niż zaakceptować niektóre
nieprawidłowe programy. Chociaż kod _może_ być w porządku, jeśli kompilator
Rusta nie ma wystarczających informacji, aby być pewnym, odrzuci kod. W tych
przypadkach możesz użyć kodu unsafe, aby powiedzieć kompilatorowi: "Zaufaj mi,
wiem, co robię." Bądź jednak ostrzeżony, że używasz unsafe Rust na własne
ryzyko: jeśli użyjesz kodu unsafe niepoprawnie, mogą wystąpić problemy z powodu
niebezpieczeństwa pamięci, takie jak dereferencjonowanie wskaźnika null.

Innym powodem, dla którego Rust ma unsafe alter ego, jest to, że podstawowy
sprzęt komputerowy jest z natury niebezpieczny. Gdyby Rust nie pozwalał ci
wykonywać operacji unsafe, nie mógłbyś wykonywać pewnych zadań. Rust musi
pozwolić ci na programowanie systemów niskiego poziomu, takie jak bezpośrednia
interakcja z systemem operacyjnym lub nawet pisanie własnego systemu
operacyjnego. Praca z programowaniem systemów niskiego poziomu jest jednym z
celów języka. Zbadajmy, co możemy zrobić z unsafe Rust i jak to zrobić.

<!-- Old headings. Do not remove or links may break. -->

<a id="unsafe-superpowers"></a>

### Wykonywanie Unsafe Supermoc

Aby przełączyć się na unsafe Rust, użyj słowa kluczowego `unsafe`, a następnie
rozpocznij nowy blok, który zawiera kod unsafe. Możesz wykonać pięć akcji w
unsafe Rust, których nie możesz w bezpiecznym Rust, które nazywamy _unsafe
supermocami_. Te supermoce obejmują możliwość:

1. Dereferencjonowania surowego wskaźnika.
1. Wywołania funkcji lub metody unsafe.
1. Dostępu lub modyfikacji mutowalnej zmiennej statycznej.
1. Implementacji cechy unsafe.
1. Dostępu do pól `union`.

Ważne jest, aby zrozumieć, że `unsafe` nie wyłącza sprawdzacza pożyczek ani nie
wyłącza żadnych innych kontroli bezpieczeństwa Rusta: jeśli użyjesz referencji
w kodzie unsafe, nadal będzie sprawdzana. Słowo kluczowe `unsafe` daje ci tylko
dostęp do tych pięciu funkcji, które następnie nie są sprawdzane przez
kompilator pod kątem bezpieczeństwa pamięci. Nadal otrzymasz pewien stopień
bezpieczeństwa wewnątrz bloku unsafe.

Ponadto `unsafe` nie oznacza, że kod wewnątrz bloku jest koniecznie
niebezpieczny lub że na pewno będzie miał problemy z bezpieczeństwem pamięci:
intencją jest to, że jako programista zapewnisz, że kod wewnątrz bloku `unsafe`
będzie uzyskiwać dostęp do pamięci w prawidłowy sposób.

Ludzie są omylni i błędy się zdarzają, ale wymagając, aby te pięć operacji
unsafe było wewnątrz bloków oznaczonych `unsafe`, będziesz wiedział, że
wszelkie błędy związane z bezpieczeństwem pamięci muszą być w bloku `unsafe`.
Utrzymuj bloki `unsafe` małe; będziesz wdzięczny później, gdy będziesz badać
błędy pamięci.

Aby izolować kod unsafe tak bardzo, jak to możliwe, najlepiej jest zamknąć taki
kod w bezpiecznej abstrakcji i zapewnić bezpieczne API, o czym porozmawiamy
później w rozdziale, gdy zbadamy funkcje i metody unsafe. Części biblioteki
standardowej są zaimplementowane jako bezpieczne abstrakcje nad kodem unsafe,
który został zaudytowany. Opakowywanie kodu unsafe w bezpieczną abstrakcję
zapobiega wyciekom użycia `unsafe` do wszystkich miejsc, w których ty lub twoi
użytkownicy mogą chcieć użyć funkcjonalności zaimplementowanej z kodem unsafe,
ponieważ używanie bezpiecznej abstrakcji jest bezpieczne.

Przyjrzyjmy się każdej z pięciu unsafe supermoc po kolei. Przyjrzymy się
również niektórym abstrakcjom, które zapewniają bezpieczny interfejs do kodu
unsafe.

### Dereferencjonowanie Surowego Wskaźnika

W Rozdziale 4, w sekcji ["Wiszące Referencje"][dangling-references]<!-- ignore
-->, wspomnieliśmy, że kompilator zapewnia, że referencje są zawsze prawidłowe.
Unsafe Rust ma dwa nowe typy zwane _surowymi wskaźnikami_, które są podobne do
referencji. Podobnie jak referencje, surowe wskaźniki mogą być niemutowalne lub
mutowalne i są zapisywane jako `*const T` i `*mut T`, odpowiednio. Gwiazdka nie
jest operatorem dereferencji; jest częścią nazwy typu. W kontekście surowych
wskaźników _niemutowalny_ oznacza, że wskaźnik nie może być bezpośrednio
przypisany po dereferencjonowaniu.

W odróżnieniu od referencji i inteligentnych wskaźników, surowe wskaźniki:

- Mogą ignorować reguły pożyczania, mając zarówno niemutowalne, jak i mutowalne
  wskaźniki lub wiele mutowalnych wskaźników do tej samej lokalizacji
- Nie są gwarantowane, że wskazują na prawidłową pamięć
- Mogą być null
- Nie implementują żadnego automatycznego czyszczenia

Rezygnując z wymuszania tych gwarancji przez Rusta, możesz zrezygnować z
gwarantowanego bezpieczeństwa w zamian za większą wydajność lub możliwość
interfejsu z innym językiem lub sprzętem, gdzie gwarancje Rusta nie mają
zastosowania.

Listing 20-1 pokazuje, jak utworzyć niemutowalny i mutowalny surowy wskaźnik.

<Listing number="20-1" caption="Tworzenie surowych wskaźników za pomocą operatorów surowego pożyczania">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-01/src/main.rs:here}}
```

</Listing>

Zauważ, że nie zawieramy słowa kluczowego `unsafe` w tym kodzie. Możemy tworzyć
surowe wskaźniki w bezpiecznym kodzie; po prostu nie możemy dereferencjonować
surowych wskaźników poza blokiem unsafe, jak zobaczysz za chwilę.

Utworzyliśmy surowe wskaźniki używając operatorów surowego pożyczania: `&raw
const num` tworzy niemutowalny surowy wskaźnik `*const i32`, a `&raw mut num`
tworzy mutowalny surowy wskaźnik `*mut i32`. Ponieważ utworzyliśmy je
bezpośrednio ze zmiennej lokalnej, wiemy, że te konkretne surowe wskaźniki są
prawidłowe, ale nie możemy założyć tego o każdym surowym wskaźniku.

Aby to zademonstrować, następnie utworzymy surowy wskaźnik, którego ważności
nie możemy być tak pewni, używając słowa kluczowego `as` do rzutowania wartości
zamiast używania operatora surowego pożyczania. Listing 20-2 pokazuje, jak
utworzyć surowy wskaźnik do dowolnej lokalizacji w pamięci. Próba użycia
dowolnej pamięci jest niezdefiniowana: mogą być dane pod tym adresem lub nie,
kompilator może zoptymalizować kod tak, że nie ma dostępu do pamięci, lub
program może zakończyć się błędem segmentacji. Zazwyczaj nie ma dobrego powodu,
aby pisać taki kod, szczególnie w przypadkach, gdy możesz użyć operatora
surowego pożyczania zamiast tego, ale jest to możliwe.

<Listing number="20-2" caption="Tworzenie surowego wskaźnika do dowolnego adresu pamięci">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-02/src/main.rs:here}}
```

</Listing>

Przypomnij sobie, że możemy tworzyć surowe wskaźniki w bezpiecznym kodzie, ale
nie możemy dereferencjonować surowych wskaźników i odczytywać danych, na które
wskazują. W Listingu 20-3 używamy operatora dereferencji `*` na surowym
wskaźniku, który wymaga bloku `unsafe`.

<Listing number="20-3" caption="Dereferencjonowanie surowych wskaźników w bloku `unsafe`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-03/src/main.rs:here}}
```

</Listing>

Utworzenie wskaźnika nie szkodzi; dopiero gdy próbujemy uzyskać dostęp do
wartości, na którą wskazuje, możemy skończyć z nieprawidłową wartością.

Zauważ również, że w Listingach 20-1 i 20-3 utworzyliśmy surowe wskaźniki
`*const i32` i `*mut i32`, które oba wskazywały na tę samą lokalizację pamięci,
gdzie przechowywane jest `num`. Gdybyśmy zamiast tego spróbowali utworzyć
niemutowalną i mutowalną referencję do `num`, kod by się nie skompilował,
ponieważ reguły własności Rusta nie pozwalają na mutowalną referencję w tym
samym czasie co jakiekolwiek niemutowalne referencje. Z surowymi wskaźnikami
możemy utworzyć mutowalny wskaźnik i niemutowalny wskaźnik do tej samej
lokalizacji i zmieniać dane przez mutowalny wskaźnik, potencjalnie tworząc
wyścig danych. Bądź ostrożny!

Ze wszystkimi tymi niebezpieczeństwami, dlaczego kiedykolwiek użyłbyś surowych
wskaźników? Jednym z głównych przypadków użycia jest interfejs z kodem C, jak
zobaczysz w następnej sekcji. Innym przypadkiem jest budowanie bezpiecznych
abstrakcji, których sprawdzacz pożyczek nie rozumie. Przedstawimy funkcje
unsafe, a następnie przyjrzymy się przykładowi bezpiecznej abstrakcji, która
używa kodu unsafe.

### Wywołanie Funkcji lub Metody Unsafe

Drugim typem operacji, którą możesz wykonać w bloku unsafe, jest wywołanie
funkcji unsafe. Funkcje i metody unsafe wyglądają dokładnie jak zwykłe funkcje
i metody, ale mają dodatkowe `unsafe` przed resztą definicji. Słowo kluczowe
`unsafe` w tym kontekście wskazuje, że funkcja ma wymagania, które musimy
spełnić, gdy wywołujemy tę funkcję, ponieważ Rust nie może zagwarantować, że
spełniliśmy te wymagania. Wywołując funkcję unsafe w bloku `unsafe`, mówimy, że
przeczytaliśmy dokumentację tej funkcji i bierzemy odpowiedzialność za
przestrzeganie kontraktów funkcji.

Oto funkcja unsafe o nazwie `dangerous`, która nie robi nic w swoim ciele:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-01-unsafe-fn/src/main.rs:here}}
```

Musimy wywołać funkcję `dangerous` w oddzielnym bloku `unsafe`. Jeśli
spróbujemy wywołać `dangerous` bez bloku `unsafe`, otrzymamy błąd:

```console
{{#include ../listings/ch20-advanced-features/output-only-01-missing-unsafe/output.txt}}
```

Z blokiem `unsafe` zapewniamy Rustowi, że przeczytaliśmy dokumentację funkcji,
rozumiemy, jak jej prawidłowo używać, i zweryfikowaliśmy, że spełniamy kontrakt
funkcji.

Aby wykonać operacje unsafe w ciele funkcji `unsafe`, nadal musisz użyć bloku
`unsafe`, tak jak w zwykłej funkcji, a kompilator ostrzeże cię, jeśli
zapomnisz. To pomaga nam utrzymywać bloki `unsafe` tak małe, jak to możliwe,
ponieważ operacje unsafe mogą nie być potrzebne w całym ciele funkcji.

#### Tworzenie Bezpiecznej Abstrakcji nad Kodem Unsafe

To, że funkcja zawiera kod unsafe, nie oznacza, że musimy oznaczyć całą funkcję
jako unsafe. W rzeczywistości opakowywanie kodu unsafe w bezpieczną funkcję
jest powszechną abstrakcją. Jako przykład zbadajmy funkcję `split_at_mut` z
biblioteki standardowej, która wymaga pewnego kodu unsafe. Zbadamy, jak
moglibyśmy ją zaimplementować. Ta bezpieczna metoda jest zdefiniowana na
mutowalnych wycinkach: przyjmuje jeden wycinek i tworzy dwa, dzieląc wycinek
przy indeksie podanym jako argument. Listing 20-4 pokazuje, jak użyć
`split_at_mut`.

<Listing number="20-4" caption="Użycie bezpiecznej funkcji `split_at_mut`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-04/src/main.rs:here}}
```

</Listing>

Nie możemy zaimplementować tej funkcji używając tylko bezpiecznego Rusta. Próba
mogłaby wyglądać jak Listing 20-5, który się nie skompiluje. Dla uproszczenia
zaimplementujemy `split_at_mut` jako funkcję, a nie metodę, i tylko dla
wycinków wartości `i32`, a nie dla typu generycznego `T`.

<Listing number="20-5" caption="Próba implementacji `split_at_mut` używając tylko bezpiecznego Rusta">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-05/src/main.rs:here}}
```

</Listing>

Ta funkcja najpierw pobiera całkowitą długość wycinka. Następnie zapewnia, że
indeks podany jako parametr jest w wycinka, sprawdzając, czy jest mniejszy lub
równy długości. Asercja oznacza, że jeśli przekażemy indeks większy niż długość,
aby podzielić wycinek, funkcja spanikuje, zanim spróbuje użyć tego indeksu.

Następnie zwracamy dwa mutowalne wycinki w krotce: jeden od początku
oryginalnego wycinka do indeksu `mid` i drugi od `mid` do końca wycinka.

Gdy spróbujemy skompilować kod w Listingu 20-5, otrzymamy błąd:

```console
{{#include ../listings/ch20-advanced-features/listing-20-05/output.txt}}
```

Sprawdzacz pożyczek Rusta nie może zrozumieć, że pożyczamy różne części wycinka;
wie tylko, że pożyczamy z tego samego wycinka dwa razy. Pożyczanie różnych
części wycinka jest fundamentalnie w porządku, ponieważ dwa wycinki się nie
nakładają, ale Rust nie jest wystarczająco inteligentny, aby to wiedzieć. Gdy
wiemy, że kod jest w porządku, ale Rust nie wie, nadszedł czas, aby sięgnąć po
kod unsafe.

Listing 20-6 pokazuje, jak użyć bloku `unsafe`, surowego wskaźnika i niektórych
wywołań funkcji unsafe, aby implementacja `split_at_mut` działała.

<Listing number="20-6" caption="Użycie kodu unsafe w implementacji funkcji `split_at_mut`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-06/src/main.rs:here}}
```

</Listing>

Przypomnij sobie z sekcji ["Typ Wycinka"][the-slice-type]<!-- ignore --> w
Rozdziale 4, że wycinek to wskaźnik do pewnych danych i długość wycinka.
Używamy metody `len`, aby uzyskać długość wycinka, i metody `as_mut_ptr`, aby
uzyskać dostęp do surowego wskaźnika wycinka. W tym przypadku, ponieważ mamy
mutowalny wycinek wartości `i32`, `as_mut_ptr` zwraca surowy wskaźnik typu
`*mut i32`, który przechowaliśmy w zmiennej `ptr`.

Zachowujemy asercję, że indeks `mid` jest w wycinka. Następnie przechodzimy do
kodu unsafe: funkcja `slice::from_raw_parts_mut` przyjmuje surowy wskaźnik i
długość i tworzy wycinek. Używamy tej funkcji do utworzenia wycinka, który
zaczyna się od `ptr` i ma długość `mid` elementów. Następnie wywołujemy metodę
`add` na `ptr` z `mid` jako argumentem, aby uzyskać surowy wskaźnik, który
zaczyna się od `mid`, i tworzymy wycinek używając tego wskaźnika i pozostałej
liczby elementów po `mid` jako długości.

Funkcja `slice::from_raw_parts_mut` jest unsafe, ponieważ przyjmuje surowy
wskaźnik i musi ufać, że ten wskaźnik jest prawidłowy. Metoda `add` na surowych
wskaźnikach jest również unsafe, ponieważ musi ufać, że lokalizacja przesunięcia
jest również prawidłowym wskaźnikiem. Dlatego musieliśmy umieścić blok `unsafe`
wokół naszych wywołań `slice::from_raw_parts_mut` i `add`, abyśmy mogli je
wywołać. Patrząc na kod i dodając asercję, że `mid` musi być mniejsze lub równe
`len`, możemy stwierdzić, że wszystkie surowe wskaźniki używane w bloku
`unsafe` będą prawidłowymi wskaźnikami do danych w wycinka. To jest akceptowalne
i odpowiednie użycie `unsafe`.

Zauważ, że nie musimy oznaczać wynikowej funkcji `split_at_mut` jako `unsafe` i
możemy wywołać tę funkcję z bezpiecznego Rusta. Utworzyliśmy bezpieczną
abstrakcję do kodu unsafe z implementacją funkcji, która używa kodu `unsafe` w
bezpieczny sposób, ponieważ tworzy tylko prawidłowe wskaźniki z
danych, do których ta funkcja ma dostęp.

W przeciwieństwie do tego, użycie `slice::from_raw_parts_mut` w Listingu 20-7
prawdopodobnie spowoduje awarię, gdy wycinek zostanie użyty. Ten kod przyjmuje
dowolną lokalizację pamięci i tworzy wycinek o długości 10 000 elementów.

<Listing number="20-7" caption="Tworzenie wycinka z dowolnej lokalizacji pamięci">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-07/src/main.rs:here}}
```

</Listing>

Nie posiadamy pamięci w tej dowolnej lokalizacji i nie ma gwarancji, że wycinek,
który tworzy ten kod, zawiera prawidłowe wartości `i32`. Próba użycia `values`
tak, jakby był prawidłowym wycinkiem, skutkuje niezdefiniowanym zachowaniem.

#### Użycie Funkcji `extern` do Wywołania Kodu Zewnętrznego

Czasami twój kod Rust może potrzebować wchodzić w interakcję z kodem napisanym
w innym języku. W tym celu Rust ma słowo kluczowe `extern`, które ułatwia
tworzenie i używanie _Foreign Function Interface (FFI)_, który jest sposobem dla
języka programowania na definiowanie funkcji i umożliwienie innemu (obcemu)
językowi programowania wywoływania tych funkcji.

Listing 20-8 demonstruje, jak skonfigurować integrację z funkcją `abs` z
biblioteki standardowej C. Funkcje zadeklarowane w blokach `extern` są ogólnie
niebezpieczne do wywołania z kodu Rust, więc bloki `extern` muszą być również
oznaczone `unsafe`. Powodem jest to, że inne języki nie wymuszają reguł i
gwarancji Rusta, a Rust nie może ich sprawdzić, więc odpowiedzialność spada na
programistę, aby zapewnić bezpieczeństwo.

<Listing number="20-8" file-name="src/main.rs" caption="Deklarowanie i wywoływanie funkcji `extern` zdefiniowanej w innym języku">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-08/src/main.rs}}
```

</Listing>

W bloku `unsafe extern "C"` wymieniamy nazwy i sygnatury funkcji zewnętrznych z
innego języka, które chcemy wywołać. Część `"C"` definiuje, którego _application
binary interface (ABI)_ używa funkcja zewnętrzna: ABI definiuje, jak wywołać
funkcję na poziomie asemblera. ABI `"C"` jest najczęstsze i podąża za ABI języka
programowania C. Informacje o wszystkich ABI obsługiwanych przez Rusta są
dostępne w [Rust Reference][ABI].

Każdy element zadeklarowany w bloku `unsafe extern` jest domyślnie unsafe.
Jednak niektóre funkcje FFI *są* bezpieczne do wywołania. Na przykład funkcja
`abs` z biblioteki standardowej C nie ma żadnych względów bezpieczeństwa pamięci
i wiemy, że może być wywołana z dowolnym `i32`. W takich przypadkach możemy użyć
słowa kluczowego `safe`, aby powiedzieć, że ta konkretna funkcja jest bezpieczna
do wywołania, nawet jeśli jest w bloku `unsafe extern`. Po wprowadzeniu tej
zmiany wywołanie jej nie wymaga już bloku `unsafe`, jak pokazano w Listingu 20-9.

<Listing number="20-9" file-name="src/main.rs" caption="Jawne oznaczanie funkcji jako `safe` w bloku `unsafe extern` i bezpieczne jej wywoływanie">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-09/src/main.rs}}
```

</Listing>

Oznaczenie funkcji jako `safe` nie czyni jej z natury bezpieczną! Zamiast tego
jest to jak obietnica, którą składasz Rustowi, że jest bezpieczna. To nadal
twoja odpowiedzialność, aby upewnić się, że ta obietnica jest dotrzymana!

#### Wywoływanie Funkcji Rust z Innych Języków

Możemy również użyć `extern`, aby utworzyć interfejs, który pozwala innym
językom wywoływać funkcje Rust. Zamiast tworzyć cały blok `extern`, dodajemy
słowo kluczowe `extern` i określamy ABI do użycia tuż przed słowem kluczowym
`fn` dla odpowiedniej funkcji. Musimy również dodać adnotację
`#[unsafe(no_mangle)]`, aby powiedzieć kompilatorowi Rust, aby nie zniekształcał
nazwy tej funkcji. _Zniekształcanie_ to gdy kompilator zmienia nazwę, którą
nadaliśmy funkcji, na inną nazwę, która zawiera więcej informacji dla innych
części procesu kompilacji do konsumpcji, ale jest mniej czytelna dla człowieka.
Każdy kompilator języka programowania zniekształca nazwy nieco inaczej, więc aby
funkcja Rust była nazywalna przez inne języki, musimy wyłączyć zniekształcanie
nazw kompilatora Rust. Jest to unsafe, ponieważ mogą wystąpić kolizje nazw
między bibliotekami bez wbudowanego zniekształcania, więc to nasza
odpowiedzialność, aby upewnić się, że wybrana nazwa jest bezpieczna do
eksportowania bez zniekształcania.

W poniższym przykładzie udostępniamy funkcję `call_from_c` z kodu C, po
skompilowaniu jej do biblioteki współdzielonej i połączeniu z C:

```
#[unsafe(no_mangle)]
pub extern "C" fn call_from_c() {
    println!("Just called a Rust function from C!");
}
```

To użycie `extern` wymaga `unsafe` tylko w atrybucie, a nie w bloku `extern`.

### Dostęp lub Modyfikacja Mutowalnej Zmiennej Statycznej

W tej książce nie rozmawialiśmy jeszcze o zmiennych globalnych, które Rust
obsługuje, ale które mogą być problematyczne z regułami własności Rusta. Jeśli
dwa wątki uzyskują dostęp do tej samej mutowalnej zmiennej globalnej, może to
spowodować wyścig danych.

W Rust zmienne globalne nazywane są zmiennymi _statycznymi_. Listing 20-10
pokazuje przykładową deklarację i użycie zmiennej statycznej z wycinkiem ciągu
jako wartością.

<Listing number="20-10" file-name="src/main.rs" caption="Definiowanie i używanie niemutowalnej zmiennej statycznej">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-10/src/main.rs}}
```

</Listing>

Zmienne statyczne są podobne do stałych, które omówiliśmy w sekcji ["Deklarowanie
Stałych"][constants]<!-- ignore --> w Rozdziale 3. Nazwy zmiennych statycznych
są konwencjonalnie w `SCREAMING_SNAKE_CASE`. Zmienne statyczne mogą przechowywać
tylko referencje z czasem życia `'static`, co oznacza, że kompilator Rust może
określić czas życia i nie musimy go jawnie adnotować. Dostęp do niemutowalnej
zmiennej statycznej jest bezpieczny.

Subtelna różnica między stałymi a niemutowalnymi zmiennymi statycznymi polega na
tym, że wartości w zmiennej statycznej mają stały adres w pamięci. Użycie
wartości zawsze będzie uzyskiwać dostęp do tych samych danych. Stałe, z drugiej
strony, mogą duplikować swoje dane za każdym razem, gdy są używane. Inną
różnicą jest to, że zmienne statyczne mogą być mutowalne. Dostęp i modyfikacja
mutowalnych zmiennych statycznych jest _unsafe_. Listing 20-11 pokazuje, jak
zadeklarować, uzyskać dostęp i zmodyfikować mutowalną zmienną statyczną o nazwie
`COUNTER`.

<Listing number="20-11" file-name="src/main.rs" caption="Odczytywanie lub zapisywanie do mutowalnej zmiennej statycznej jest unsafe.">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-11/src/main.rs}}
```

</Listing>

Podobnie jak ze zwykłymi zmiennymi, określamy mutowalność używając słowa
kluczowego `mut`. Każdy kod, który czyta lub zapisuje z `COUNTER`, musi być w
bloku `unsafe`. Kod w Listingu 20-11 kompiluje się i wypisuje `COUNTER: 3`, jak
byśmy oczekiwali, ponieważ jest jednowątkowy. Posiadanie wielu wątków
uzyskujących dostęp do `COUNTER` prawdopodobnie spowodowałoby wyścigi danych,
więc jest to niezdefiniowane zachowanie. Dlatego musimy oznaczyć całą funkcję
jako `unsafe` i udokumentować ograniczenie bezpieczeństwa, aby każdy wywołujący
funkcję wiedział, co może, a czego nie może robić bezpiecznie.

Za każdym razem, gdy piszemy funkcję unsafe, idiomatyczne jest pisanie komentarza
zaczynającego się od `SAFETY` i wyjaśniającego, co wywołujący musi zrobić, aby
bezpiecznie wywołać funkcję. Podobnie, za każdym razem, gdy wykonujemy operację
unsafe, idiomatyczne jest pisanie komentarza zaczynającego się od `SAFETY`, aby
wyjaśnić, jak reguły bezpieczeństwa są przestrzegane.

Dodatkowo kompilator domyślnie odmówi każdej próby utworzenia referencji do
mutowalnej zmiennej statycznej przez lint kompilatora. Musisz albo jawnie
zrezygnować z ochrony tego linta, dodając adnotację
`#[allow(static_mut_refs)]`, albo uzyskać dostęp do mutowalnej zmiennej
statycznej przez surowy wskaźnik utworzony za pomocą jednego z operatorów
surowego pożyczania. Obejmuje to przypadki, w których referencja jest tworzona
niewidocznie, jak gdy jest używana w `println!` w tym listingu kodu. Wymaganie,
aby referencje do statycznych mutowalnych zmiennych były tworzone przez surowe
wskaźniki, pomaga uczynić wymagania bezpieczeństwa dla ich użycia bardziej
oczywistymi.

Z mutowalnymi danymi, które są globalnie dostępne, trudno jest zapewnić, że nie
ma wyścigów danych, dlatego Rust uważa mutowalne zmienne statyczne za unsafe.
Tam, gdzie to możliwe, preferowane jest używanie technik współbieżności i
inteligentnych wskaźników bezpiecznych dla wątków, które omówiliśmy w Rozdziale
16, aby kompilator sprawdzał, że dostęp do danych z różnych wątków jest
wykonywany bezpiecznie.

### Implementacja Cechy Unsafe

Możemy użyć `unsafe` do zaimplementowania cechy unsafe. Cecha jest unsafe, gdy
przynajmniej jedna z jej metod ma jakiś niezmiennik, którego kompilator nie może
zweryfikować. Deklarujemy, że cecha jest `unsafe`, dodając słowo kluczowe
`unsafe` przed `trait` i oznaczając implementację cechy jako `unsafe` również,
jak pokazano w Listingu 20-12.

<Listing number="20-12" caption="Definiowanie i implementacja cechy unsafe">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-12/src/main.rs:here}}
```

</Listing>

Używając `unsafe impl`, obiecujemy, że będziemy przestrzegać niezmienników,
których kompilator nie może zweryfikować.

Jako przykład przypomnij sobie cechy znacznikowe `Send` i `Sync`, które
omówiliśmy w sekcji ["Rozszerzalna Współbieżność z `Send` i
`Sync`"][send-and-sync]<!-- ignore --> w Rozdziale 16: kompilator implementuje
te cechy automatycznie, jeśli nasze typy są całkowicie złożone z innych typów,
które implementują `Send` i `Sync`. Jeśli zaimplementujemy typ, który zawiera
typ, który nie implementuje `Send` lub `Sync`, taki jak surowe wskaźniki, i
chcemy oznaczyć ten typ jako `Send` lub `Sync`, musimy użyć `unsafe`. Rust nie
może zweryfikować, że nasz typ przestrzega gwarancji, że może być bezpiecznie
wysłany między wątkami lub dostępny z wielu wątków; dlatego musimy wykonać te
sprawdzenia ręcznie i wskazać to za pomocą `unsafe`.

### Dostęp do Pól Unii

Ostatnia akcja, która działa tylko z `unsafe`, to dostęp do pól unii. *Unia*
jest podobna do `struct`, ale tylko jedno zadeklarowane pole jest używane w
konkretnej instancji na raz. Unie są używane głównie do interfejsu z uniami w
kodzie C. Dostęp do pól unii jest unsafe, ponieważ Rust nie może zagwarantować
typu danych obecnie przechowywanych w instancji unii. Możesz dowiedzieć się
więcej o uniach w [Rust Reference][unions].

### Użycie Miri do Sprawdzania Kodu Unsafe

Pisząc kod unsafe, możesz chcieć sprawdzić, czy to, co napisałeś, faktycznie
jest bezpieczne i poprawne. Jednym z najlepszych sposobów na to jest użycie
Miri, oficjalnego narzędzia Rust do wykrywania niezdefiniowanego zachowania.
Podczas gdy sprawdzacz pożyczek jest narzędziem _statycznym_, które działa w
czasie kompilacji, Miri jest narzędziem _dynamicznym_, które działa w czasie
wykonania. Sprawdza twój kod, uruchamiając twój program lub jego zestaw testów
i wykrywając, gdy naruszasz reguły, które rozumie o tym, jak Rust powinien
działać.

Użycie Miri wymaga nocnej kompilacji Rusta (o której mówimy więcej w [Dodatku
G: Jak Rust Jest Tworzony i "Nightly Rust"][nightly]<!-- ignore -->). Możesz
zainstalować zarówno nocną wersję Rusta, jak i narzędzie Miri, wpisując `rustup
+nightly component add miri`. To nie zmienia wersji Rusta używanej przez twój
projekt; tylko dodaje narzędzie do twojego systemu, abyś mógł go używać, gdy
chcesz. Możesz uruchomić Miri na projekcie, wpisując `cargo +nightly miri run`
lub `cargo +nightly miri test`.

Jako przykład tego, jak pomocne może to być, rozważ, co się dzieje, gdy
uruchomimy to przeciwko Listingowi 20-7.

```console
{{#include ../listings/ch20-advanced-features/listing-20-07/output.txt}}
```

Miri poprawnie ostrzega nas, że rzutujemy liczbę całkowitą na wskaźnik, co może
być problemem, ale Miri nie może określić, czy problem istnieje, ponieważ nie
wie, jak wskaźnik powstał. Następnie Miri zwraca błąd, gdzie Listing 20-7 ma
niezdefiniowane zachowanie, ponieważ mamy wiszący wskaźnik. Dzięki Miri teraz
wiemy, że istnieje ryzyko niezdefiniowanego zachowania i możemy pomyśleć o tym,
jak uczynić kod bezpiecznym. W niektórych przypadkach Miri może nawet
rekomendować, jak naprawić błędy.

Miri nie wyłapuje wszystkiego, co możesz zrobić źle, pisząc kod unsafe. Miri
jest narzędziem analizy dynamicznej, więc wyłapuje tylko problemy z kodem,
który faktycznie jest uruchamiany. Oznacza to, że będziesz musiał używać go w
połączeniu z dobrymi technikami testowania, aby zwiększyć swoją pewność co do
kodu unsafe, który napisałeś. Miri również nie obejmuje każdego możliwego
sposobu, w jaki twój kod może być niepoprawny.

Innymi słowy: jeśli Miri _wyłapie_ problem, wiesz, że jest błąd, ale to, że
Miri _nie_ wyłapie błędu, nie oznacza, że nie ma problemu. Może jednak wyłapać
wiele. Spróbuj uruchomić go na innych przykładach kodu unsafe w tym rozdziale i
zobacz, co powie!

Możesz dowiedzieć się więcej o Miri w [jego repozytorium GitHub][miri].

<!-- Old headings. Do not remove or links may break. -->

<a id="when-to-use-unsafe-code"></a>

### Poprawne Używanie Kodu Unsafe

Używanie `unsafe` do użycia jednej z pięciu omówionych supermoc nie jest złe ani
nawet źle widziane, ale trudniej jest uzyskać poprawny kod `unsafe`, ponieważ
kompilator nie może pomóc w przestrzeganiu bezpieczeństwa pamięci. Gdy masz
powód do użycia kodu `unsafe`, możesz to zrobić, a posiadanie jawnej adnotacji
`unsafe` ułatwia śledzenie źródła problemów, gdy się pojawią. Za każdym razem,
gdy piszesz kod unsafe, możesz użyć Miri, aby pomóc ci być bardziej pewnym, że
kod, który napisałeś, przestrzega reguł Rusta.

Aby znacznie głębiej zbadać, jak efektywnie pracować z unsafe Rust, przeczytaj
oficjalny przewodnik Rusta dla `unsafe`, [The Rustonomicon][nomicon].

[dangling-references]: ch04-02-references-and-borrowing.html#dangling-references
[ABI]: ../reference/items/external-blocks.html#abi
[constants]: ch03-01-variables-and-mutability.html#declaring-constants
[send-and-sync]: ch16-04-extensible-concurrency-sync-and-send.html
[the-slice-type]: ch04-03-slices.html#the-slice-type
[unions]: ../reference/items/unions.html
[miri]: https://github.com/rust-lang/miri
[editions]: appendix-05-editions.html
[nightly]: appendix-07-nightly-rust.html
[nomicon]: https://doc.rust-lang.org/nomicon/
