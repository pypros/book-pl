## Współbieżność ze współdzielonym stanem

Przekazywanie komunikatów to dobry sposób na obsługę współbieżności, ale nie jest to jedyny sposób.
Inną metodą byłoby, aby wiele wątków miało dostęp do tych samych współdzielonych danych.
Rozważ tę część sloganu z dokumentacji języka Go ponownie: "Nie
komunikuj się przez współdzielenie pamięci."

Jak wyglądałaby komunikacja przez współdzielenie pamięci? Ponadto, dlaczego
entuzjaści przekazywania komunikatów ostrzegają przed używaniem współdzielenia pamięci?

W pewnym sensie kanały w każdym języku programowania są podobne do pojedynczej własności,
ponieważ gdy przenosisz wartość w dół kanału, nie powinieneś już używać tej
wartości. Współbieżność ze współdzieloną pamięcią jest jak wielokrotna własność: Wiele wątków
może uzyskać dostęp do tej samej lokalizacji pamięci w tym samym czasie. Jak widziałeś w Rozdziale 15,
gdzie inteligentne wskaźniki umożliwiły wielokrotną własność, wielokrotna własność może
dodać złożoność, ponieważ ci różni właściciele wymagają zarządzania. System typów Rusta
i zasady własności bardzo pomagają w prawidłowym zarządzaniu tym. Dla
przykładu przyjrzyjmy się muteksom, jednemu z bardziej powszechnych prymitywów współbieżności
dla współdzielonej pamięci.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-mutexes-to-allow-access-to-data-from-one-thread-at-a-time"></a>

### Kontrolowanie dostępu za pomocą muteksów

_Mutex_ to skrót od _mutual exclusion_ (wzajemne wykluczenie), ponieważ muteks pozwala tylko
jednemu wątkowi na dostęp do pewnych danych w danym momencie. Aby uzyskać dostęp do danych w
muteksie, wątek musi najpierw zasygnalizować, że chce dostępu, prosząc o nabycie
blokady muteksu. _Blokada_ to struktura danych, która jest częścią muteksu, która
śledzi, kto obecnie ma wyłączny dostęp do danych. Dlatego
muteks jest opisywany jako _strzegący_ danych, które przechowuje, za pomocą systemu blokowania.

Muteksy mają reputację trudnych w użyciu, ponieważ musisz
pamiętać o dwóch zasadach:

1. Musisz spróbować nabyć blokadę przed użyciem danych.
2. Gdy skończysz z danymi, które muteks strzeże, musisz odblokować
   dane, aby inne wątki mogły nabyć blokadę.

Dla metafory z prawdziwego świata dla muteksu wyobraź sobie dyskusję panelową na
konferencji z tylko jednym mikrofonem. Zanim panelista może mówić, musi
poprosić lub zasygnalizować, że chce użyć mikrofonu. Gdy dostanie
mikrofon, może mówić tak długo, jak chce, a następnie przekazać
mikrofon następnemu paneliście, który prosi o zabranie głosu. Jeśli panelista zapomni
przekazać mikrofon, gdy skończy z nim, nikt inny nie będzie mógł
mówić. Jeśli zarządzanie współdzielonym mikrofonem pójdzie źle, panel nie będzie działał
zgodnie z planem!

Zarządzanie muteksami może być niezwykle trudne do prawidłowego wykonania, dlatego tak
wiele osób jest entuzjastycznie nastawionych do kanałów. Jednak dzięki systemowi typów Rusta
i zasadom własności nie możesz pomylić się w blokowaniu i odblokowywaniu.

#### API `Mutex<T>`

Jako przykład użycia muteksu zacznijmy od użycia muteksu w
kontekście jednowątkowym, jak pokazano w Listingu 16-12.

<Listing number="16-12" file-name="src/main.rs" caption="Eksplorowanie API `Mutex<T>` w kontekście jednowątkowym dla prostoty">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-12/src/main.rs}}
```

</Listing>

Jak w przypadku wielu typów, tworzymy `Mutex<T>` za pomocą funkcji powiązanej `new`.
Aby uzyskać dostęp do danych wewnątrz muteksu, używamy metody `lock`, aby nabyć
blokadę. To wywołanie zablokuje bieżący wątek, aby nie mógł wykonywać żadnej pracy,
dopóki nie nadejdzie nasza kolej na posiadanie blokady.

Wywołanie `lock` nie powiodłoby się, gdyby inny wątek trzymający blokadę wpadł w panikę. W
tym przypadku nikt nigdy nie byłby w stanie uzyskać blokady, więc wybraliśmy
`unwrap` i spowodowanie paniki tego wątku, jeśli jesteśmy w takiej sytuacji.

Po nabyciu blokady możemy traktować wartość zwracaną, nazwaną `num` w
tym przypadku, jako zmienną referencję do danych wewnątrz. System typów zapewnia,
że nabywamy blokadę przed użyciem wartości w `m`. Typ `m` to
`Mutex<i32>`, a nie `i32`, więc _musimy_ wywołać `lock`, aby móc użyć wartości `i32`.
Nie możemy zapomnieć; system typów nie pozwoli nam uzyskać dostępu do wewnętrznego `i32`
w inny sposób.

Wywołanie `lock` zwraca typ o nazwie `MutexGuard`, opakowany w
`LockResult`, który obsłużyliśmy wywołaniem `unwrap`. Typ `MutexGuard`
implementuje `Deref`, aby wskazywać na nasze wewnętrzne dane; typ ma również implementację `Drop`,
która automatycznie zwalnia blokadę, gdy `MutexGuard` wychodzi
poza zakres, co dzieje się na końcu wewnętrznego zakresu. W rezultacie
nie ryzykujemy zapomnienia o zwolnieniu blokady i zablokowaniu muteksu przed użyciem
przez inne wątki, ponieważ zwolnienie blokady następuje automatycznie.

Po upuszczeniu blokady możemy wydrukować wartość muteksu i zobaczyć, że byliśmy w stanie
zmienić wewnętrzne `i32` na `6`.

<!-- Old headings. Do not remove or links may break. -->

<a id="sharing-a-mutext-between-multiple-threads"></a>

#### Współdzielony dostęp do `Mutex<T>`

Teraz spróbujmy współdzielić wartość między wieloma wątkami za pomocą `Mutex<T>`. Utworzymy
10 wątków i każdy z nich zwiększy wartość licznika o 1, więc
licznik przejdzie od 0 do 10. Przykład w Listingu 16-13 będzie miał błąd
kompilatora, a my użyjemy tego błędu, aby dowiedzieć się więcej o używaniu `Mutex<T>` i jak
Rust pomaga nam używać go poprawnie.

<Listing number="16-13" file-name="src/main.rs" caption="Dziesięć wątków, każdy zwiększający licznik strzeżony przez `Mutex<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-13/src/main.rs}}
```

</Listing>

Tworzymy zmienną `counter`, aby przechowywać `i32` wewnątrz `Mutex<T>`, jak zrobiliśmy
w Listingu 16-12. Następnie tworzymy 10 wątków, iterując po zakresie
liczb. Używamy `thread::spawn` i dajemy wszystkim wątkom to samo domknięcie: takie,
które przenosi licznik do wątku, nabywa blokadę na `Mutex<T>`, wywołując
metodę `lock`, a następnie dodaje 1 do wartości w muteksie. Gdy
wątek kończy wykonywanie swojego domknięcia, `num` wyjdzie poza zakres i zwolni
blokadę, aby inny wątek mógł ją nabyć.

W głównym wątku zbieramy wszystkie uchwyty join. Następnie, jak zrobiliśmy w Listingu
16-2, wywołujemy `join` na każdym uchwycie, aby upewnić się, że wszystkie wątki się kończą. W
tym momencie główny wątek nabędzie blokadę i wydrukuje wynik tego
programu.

Zasugerowaliśmy, że ten przykład się nie skompiluje. Teraz dowiedzmy się dlaczego!

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-13/output.txt}}
```

Komunikat o błędzie stwierdza, że wartość `counter` została przeniesiona w poprzedniej
iteracji pętli. Rust mówi nam, że nie możemy przenieść własności
blokady `counter` do wielu wątków. Naprawmy błąd kompilatora za pomocą
metody wielokrotnej własności, którą omawialiśmy w Rozdziale 15.

#### Wielokrotna własność z wieloma wątkami

W Rozdziale 15 daliśmy wartość wielu właścicielom, używając inteligentnego wskaźnika
`Rc<T>` do utworzenia wartości liczonej przez referencje. Zróbmy to samo tutaj i zobaczmy,
co się stanie. Opakujemy `Mutex<T>` w `Rc<T>` w Listingu 16-14 i sklonujemy
`Rc<T>` przed przeniesieniem własności do wątku.

<Listing number="16-14" file-name="src/main.rs" caption="Próba użycia `Rc<T>`, aby pozwolić wielu wątkom posiadać `Mutex<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-14/src/main.rs}}
```

</Listing>

Ponownie kompilujemy i otrzymujemy... różne błędy! Kompilator uczy nas
wiele:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-14/output.txt}}
```

Wow, ten komunikat o błędzie jest bardzo rozwlekły! Oto ważna część, na której należy się skupić:
`` `Rc<Mutex<i32>>` cannot be sent between threads safely ``. Kompilator
mówi nam również powód: `` the trait `Send` is not implemented for
`Rc<Mutex<i32>>` ``. Porozmawiamy o `Send` w następnej sekcji: To jedna z
cech, które zapewniają, że typy, których używamy z wątkami, są przeznaczone do użycia w
sytuacjach współbieżnych.

Niestety, `Rc<T>` nie jest bezpieczny do współdzielenia między wątkami. Gdy `Rc<T>`
zarządza licznikiem referencji, dodaje do licznika przy każdym wywołaniu `clone` i
odejmuje od licznika, gdy każdy klon jest usuwany. Ale nie używa żadnych
prymitywów współbieżności, aby upewnić się, że zmiany w liczniku nie mogą być
przerwane przez inny wątek. To mogłoby prowadzić do błędnych liczników—subtelnych błędów, które
mogłyby z kolei prowadzić do wycieków pamięci lub usunięcia wartości, zanim skończymy
z nią. To, czego potrzebujemy, to typ, który jest dokładnie jak `Rc<T>`, ale który wprowadza
zmiany w liczniku referencji w sposób bezpieczny dla wątków.

#### Atomowe liczenie referencji za pomocą `Arc<T>`

Na szczęście `Arc<T>` _jest_ typem jak `Rc<T>`, który jest bezpieczny do użycia w
sytuacjach współbieżnych. _a_ oznacza _atomic_ (atomowy), co oznacza, że jest to typ _atomowo
liczony przez referencje_. Atomiki to dodatkowy rodzaj prymitywu współbieżności,
którego nie omówimy szczegółowo tutaj: Zobacz dokumentację biblioteki standardowej
dla [`std::sync::atomic`][atomic]<!-- ignore --> po więcej
szczegółów. W tym momencie musisz tylko wiedzieć, że atomiki działają jak typy prymitywne,
ale są bezpieczne do współdzielenia między wątkami.

Możesz się wtedy zastanawiać, dlaczego wszystkie typy prymitywne nie są atomowe i dlaczego typy
biblioteki standardowej nie są zaimplementowane, aby używać `Arc<T>` domyślnie. Powodem jest to, że
bezpieczeństwo wątków wiąże się z karą wydajnościową, którą chcesz zapłacić tylko wtedy, gdy
naprawdę tego potrzebujesz. Jeśli po prostu wykonujesz operacje na wartościach w ramach
pojedynczego wątku, twój kod może działać szybciej, jeśli nie musi egzekwować
gwarancji, które zapewniają atomiki.

Wróćmy do naszego przykładu: `Arc<T>` i `Rc<T>` mają to samo API, więc naprawiamy
nasz program, zmieniając linię `use`, wywołanie `new` i wywołanie
`clone`. Kod w Listingu 16-15 w końcu się skompiluje i uruchomi.

<Listing number="16-15" file-name="src/main.rs" caption="Używanie `Arc<T>` do owinięcia `Mutex<T>`, aby móc współdzielić własność między wieloma wątkami">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-15/src/main.rs}}
```

</Listing>

Ten kod wydrukuje następujące:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Result: 10
```

Udało się! Policzyliśmy od 0 do 10, co może nie wydawać się bardzo imponujące, ale
nauczyło nas wiele o `Mutex<T>` i bezpieczeństwie wątków. Możesz również użyć
struktury tego programu do wykonywania bardziej skomplikowanych operacji niż tylko zwiększanie
licznika. Używając tej strategii, możesz podzielić obliczenie na niezależne
części, podzielić te części między wątki, a następnie użyć `Mutex<T>`, aby każdy
wątek zaktualizował końcowy wynik swoją częścią.

Zauważ, że jeśli wykonujesz proste operacje numeryczne, istnieją typy prostsze
niż typy `Mutex<T>` dostarczone przez [moduł `std::sync::atomic` biblioteki
standardowej][atomic]<!-- ignore -->. Te typy zapewniają bezpieczny, współbieżny,
atomowy dostęp do typów prymitywnych. Wybraliśmy użycie `Mutex<T>` z typem prymitywnym
w tym przykładzie, abyśmy mogli skoncentrować się na tym, jak działa `Mutex<T>`.

<!-- Old headings. Do not remove or links may break. -->

<a id="similarities-between-refcelltrct-and-mutextarct"></a>

### Porównanie `RefCell<T>`/`Rc<T>` i `Mutex<T>`/`Arc<T>`

Mogłeś zauważyć, że `counter` jest niezmienny, ale mogliśmy uzyskać
zmienną referencję do wartości wewnątrz niego; to oznacza, że `Mutex<T>` zapewnia
wewnętrzną zmienność, tak jak robi to rodzina `Cell`. W ten sam sposób, w jaki użyliśmy
`RefCell<T>` w Rozdziale 15, aby pozwolić nam mutować zawartość wewnątrz `Rc<T>`, używamy
`Mutex<T>` do mutowania zawartości wewnątrz `Arc<T>`.

Inny szczegół do zauważenia to to, że Rust nie może cię chronić przed wszystkimi rodzajami błędów
logicznych, gdy używasz `Mutex<T>`. Przypomnij sobie z Rozdziału 15, że używanie `Rc<T>` wiązało się
z ryzykiem tworzenia cykli referencji, gdzie dwie wartości `Rc<T>` odnoszą się do
siebie nawzajem, powodując wycieki pamięci. Podobnie `Mutex<T>` wiąże się z ryzykiem
tworzenia _zakleszczeń_. Występują one, gdy operacja musi zablokować dwa zasoby,
a dwa wątki nabyły po jednej z blokad, powodując, że czekają na
siebie nawzajem w nieskończoność. Jeśli jesteś zainteresowany zakleszczeniami, spróbuj utworzyć program Rusta,
który ma zakleszczenie; następnie zbadaj strategie łagodzenia zakleszczeń dla
muteksów w dowolnym języku i spróbuj je zaimplementować w Ruście.
Dokumentacja API biblioteki standardowej dla `Mutex<T>` i `MutexGuard` oferuje
przydatne informacje.

Zakończymy ten rozdział, rozmawiając o cechach `Send` i `Sync` oraz
o tym, jak możemy ich używać z niestandardowymi typami.

[atomic]: ../std/sync/atomic/index.html