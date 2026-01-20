## `RefCell<T>` i wzorzec wewnętrznej mutowalności

_Wewnętrzna mutowalność_ to wzorzec projektowy w Rust, który pozwala mutować
dane, nawet gdy istnieją niemutowalne referencje do tych danych; normalnie ta
akcja jest niedozwolona przez zasady pożyczania. Aby mutować dane, wzorzec używa
kodu `unsafe` wewnątrz struktury danych, aby nagiąć zwykłe zasady Rusta, które rządzą
mutacją i pożyczaniem. Kod unsafe wskazuje kompilatorowi, że sprawdzamy zasady ręcznie zamiast polegać na kompilatorze, aby je sprawdził
za nas; omówimy kod unsafe bardziej w Rozdziale 20.

Możemy używać typów, które używają wzorca wewnętrznej mutowalności, tylko gdy możemy
zapewnić, że zasady pożyczania będą przestrzegane w czasie wykonania, nawet jeśli
kompilator nie może tego zagwarantować. Kod `unsafe` jest następnie opakowany w
bezpieczne API, a zewnętrzny typ jest nadal niemutowalny.

Zbadajmy tę koncepcję, patrząc na typ `RefCell<T>`, który podąża za
wzorcem wewnętrznej mutowalności.

<!-- Old headings. Do not remove or links may break. -->

<a id="enforcing-borrowing-rules-at-runtime-with-refcellt"></a>

### Wymuszanie zasad pożyczania w czasie wykonania

W przeciwieństwie do `Rc<T>`, typ `RefCell<T>` reprezentuje pojedynczą własność nad danymi,
które przechowuje. Więc co sprawia, że `RefCell<T>` różni się od typu takiego jak `Box<T>`?
Przypomnij sobie zasady pożyczania, których nauczyłeś się w Rozdziale 4:

- W dowolnym momencie możesz mieć _albo_ jedną mutowalną referencję, albo dowolną liczbę
  niemutowalnych referencji (ale nie oba).
- Referencje muszą zawsze być prawidłowe.

Z referencjami i `Box<T>` niezmienniki zasad pożyczania są wymuszane w
czasie kompilacji. Z `RefCell<T>` te niezmienniki są wymuszane _w czasie wykonania_.
Z referencjami, jeśli złamiesz te zasady, otrzymasz błąd kompilatora. Z
`RefCell<T>`, jeśli złamiesz te zasady, twój program wywoła panikę i zakończy się.

Zalety sprawdzania zasad pożyczania w czasie kompilacji są takie, że błędy
będą wykryte wcześniej w procesie rozwoju, i nie ma wpływu na
wydajność w czasie wykonania, ponieważ cała analiza jest zakończona wcześniej. Z tych
powodów sprawdzanie zasad pożyczania w czasie kompilacji jest najlepszym wyborem w
większości przypadków, dlatego jest to domyślne w Rust.

Zaletą sprawdzania zasad pożyczania w czasie wykonania jest to, że
pewne scenariusze bezpieczne dla pamięci są wtedy dozwolone, gdzie byłyby
niedozwolone przez sprawdzanie w czasie kompilacji. Analiza statyczna, jak kompilator Rusta,
jest z natury konserwatywna. Niektóre właściwości kodu są niemożliwe do wykrycia przez
analizowanie kodu: Najbardziej znanym przykładem jest Problem Zatrzymania, który jest
poza zakresem tej książki, ale jest interesującym tematem do zbadania.

Ponieważ niektóre analizy są niemożliwe, jeśli kompilator Rusta nie może być pewien, że
kod jest zgodny z zasadami własności, może odrzucić poprawny program; w
ten sposób jest konserwatywny. Gdyby Rust zaakceptował niepoprawny program, użytkownicy
nie mogliby ufać gwarancjom, które Rust daje. Jednak jeśli Rust odrzuci
poprawny program, programista będzie miał niedogodności, ale nic
katastrofalnego nie może się zdarzyć. Typ `RefCell<T>` jest przydatny, gdy jesteś pewien, że twój
kod przestrzega zasad pożyczania, ale kompilator nie jest w stanie zrozumieć i
zagwarantować tego.

Podobnie jak `Rc<T>`, `RefCell<T>` jest tylko do użycia w scenariuszach jednowątkowych
i da ci błąd w czasie kompilacji, jeśli spróbujesz użyć go w kontekście
wielowątkowym. Porozmawiamy o tym, jak uzyskać funkcjonalność `RefCell<T>` w
programie wielowątkowym w Rozdziale 16.

Oto podsumowanie powodów wyboru `Box<T>`, `Rc<T>` lub `RefCell<T>`:

- `Rc<T>` umożliwia wielu właścicieli tych samych danych; `Box<T>` i `RefCell<T>`
  mają pojedynczych właścicieli.
- `Box<T>` pozwala na niemutowalne lub mutowalne pożyczenia sprawdzane w czasie kompilacji; `Rc<T>`
  pozwala tylko na niemutowalne pożyczenia sprawdzane w czasie kompilacji; `RefCell<T>` pozwala
  na niemutowalne lub mutowalne pożyczenia sprawdzane w czasie wykonania.
- Ponieważ `RefCell<T>` pozwala na mutowalne pożyczenia sprawdzane w czasie wykonania, możesz
  mutować wartość wewnątrz `RefCell<T>`, nawet gdy `RefCell<T>` jest
  niemutowalne.

Mutowanie wartości wewnątrz niemutowalnej wartości to wzorzec wewnętrznej mutowalności.
Spójrzmy na sytuację, w której wewnętrzna mutowalność jest przydatna i
zbadajmy, jak to jest możliwe.

<!-- Old headings. Do not remove or links may break. -->

<a id="interior-mutability-a-mutable-borrow-to-an-immutable-value"></a>

### Używanie wewnętrznej mutowalności

Konsekwencją zasad pożyczania jest to, że gdy masz niemutowalną wartość,
nie możesz jej pożyczyć mutowalnie. Na przykład ten kod się nie skompiluje:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/src/main.rs}}
```

Gdybyś spróbował skompilować ten kod, otrzymałbyś następujący błąd:

```console
{{#include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/output.txt}}
```

Jednak są sytuacje, w których byłoby przydatne, aby wartość mutowała
siebie w swoich metodach, ale wydawała się niemutowalna dla innego kodu. Kod poza
metodami wartości nie byłby w stanie mutować wartości. Używanie `RefCell<T>` jest
jednym ze sposobów uzyskania możliwości posiadania wewnętrznej mutowalności, ale `RefCell<T>`
nie omija zasad pożyczania całkowicie: Sprawdzacz pożyczeń w
kompilatorze pozwala na tę wewnętrzną mutowalność, a zasady pożyczania są sprawdzane
w czasie wykonania zamiast tego. Jeśli naruszysz zasady, otrzymasz `panic!` zamiast
błędu kompilatora.

Przepracujmy praktyczny przykład, w którym możemy użyć `RefCell<T>` do mutowania
niemutowalnej wartości i zobaczymy, dlaczego jest to przydatne.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-use-case-for-interior-mutability-mock-objects"></a>

#### Testowanie z obiektami mock

Czasami podczas testowania programista użyje typu zamiast innego typu,
aby obserwować określone zachowanie i stwierdzić, że jest poprawnie zaimplementowane.
Ten typ zastępczy nazywa się _test double_. Pomyśl o tym w
sensie dublera kaskaderskiego w filmie, gdzie osoba wchodzi i zastępuje
aktora, aby wykonać szczególnie trudną scenę. Test doubles zastępują inne
typy, gdy uruchamiamy testy. _Obiekty mock_ to specyficzne typy test
doubles, które rejestrują, co się dzieje podczas testu, abyś mógł stwierdzić, że
poprawne akcje miały miejsce.

Rust nie ma obiektów w tym samym sensie, co inne języki mają obiekty,
i Rust nie ma funkcjonalności obiektów mock wbudowanej w bibliotekę standardową,
jak niektóre inne języki. Jednak zdecydowanie możesz utworzyć strukturę, która
będzie służyć tym samym celom co obiekt mock.

Oto scenariusz, który przetestujemy: Utworzymy bibliotekę, która śledzi wartość
względem wartości maksymalnej i wysyła wiadomości na podstawie tego, jak blisko wartości maksymalnej
jest bieżąca wartość. Ta biblioteka może być użyta do śledzenia
limitu użytkownika dla liczby wywołań API, które mogą wykonać, na przykład.

Nasza biblioteka zapewni tylko funkcjonalność śledzenia, jak blisko
maksimum jest wartość i jakie wiadomości powinny być w jakich momentach. Aplikacje,
które używają naszej biblioteki, będą musiały dostarczyć mechanizm wysyłania
wiadomości: Aplikacja może pokazać wiadomość użytkownikowi bezpośrednio, wysłać
e-mail, wysłać wiadomość tekstową lub zrobić coś innego. Biblioteka nie musi
znać tego szczegółu. Wszystko, czego potrzebuje, to coś, co implementuje cechę, którą
zapewnimy, o nazwie `Messenger`. Listing 15-20 pokazuje kod biblioteki.

<Listing number="15-20" file-name="src/lib.rs" caption="Biblioteka do śledzenia, jak blisko wartość jest wartości maksymalnej i ostrzegania, gdy wartość jest na określonych poziomach">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-20/src/lib.rs}}
```

</Listing>

Jedną ważną częścią tego kodu jest to, że cecha `Messenger` ma jedną metodę
o nazwie `send`, która przyjmuje niemutowalną referencję do `self` i tekst
wiadomości. Ta cecha to interfejs, który nasz obiekt mock musi zaimplementować, aby
mock mógł być użyty w taki sam sposób jak prawdziwy obiekt. Inną ważną częścią
jest to, że chcemy przetestować zachowanie metody `set_value` na
`LimitTracker`. Możemy zmienić to, co przekazujemy dla parametru `value`, ale
`set_value` nie zwraca niczego, na czym moglibyśmy wykonać asercje. Chcemy móc
powiedzieć, że jeśli utworzymy `LimitTracker` z czymś, co implementuje
cechę `Messenger` i określoną wartością dla `max`, messenger jest informowany,
aby wysłać odpowiednie wiadomości, gdy przekazujemy różne liczby dla `value`.

Potrzebujemy obiektu mock, który zamiast wysyłać e-mail lub wiadomość tekstową, gdy
wywołujemy `send`, będzie tylko śledzić wiadomości, które ma wysłać. Możemy
utworzyć nową instancję obiektu mock, utworzyć `LimitTracker`, który używa
obiektu mock, wywołać metodę `set_value` na `LimitTracker`, a następnie sprawdzić, czy
obiekt mock ma wiadomości, których oczekujemy. Listing 15-21 pokazuje próbę
zaimplementowania obiektu mock, aby to zrobić, ale sprawdzacz pożyczeń tego nie pozwoli.

<Listing number="15-21" file-name="src/lib.rs" caption="Próba zaimplementowania `MockMessenger`, która nie jest dozwolona przez sprawdzacz pożyczeń">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-21/src/lib.rs:here}}
```

</Listing>

Ten kod testowy definiuje strukturę `MockMessenger`, która ma pole `sent_messages`
z `Vec` wartości `String`, aby śledzić wiadomości, które ma
wysłać. Definiujemy również funkcję skojarzoną `new`, aby ułatwić
tworzenie nowych wartości `MockMessenger`, które zaczynają się od pustej listy wiadomości.
Następnie implementujemy cechę `Messenger` dla `MockMessenger`, abyśmy mogli dać
`MockMessenger` do `LimitTracker`. W definicji metody `send` bierzemy
wiadomość przekazaną jako parametr i przechowujemy ją na liście `MockMessenger`
`sent_messages`.

W teście testujemy, co się dzieje, gdy `LimitTracker` jest informowany, aby ustawić
`value` na coś, co jest więcej niż 75 procent wartości `max`. Najpierw
tworzymy nowy `MockMessenger`, który zacznie się od pustej listy wiadomości.
Następnie tworzymy nowy `LimitTracker` i dajemy mu referencję do nowego
`MockMessenger` i wartość `max` równą `100`. Wywołujemy metodę `set_value` na
`LimitTracker` z wartością `80`, która jest więcej niż 75 procent ze 100.
Następnie stwierdzamy, że lista wiadomości, którą `MockMessenger` śledzi,
powinna teraz mieć jedną wiadomość.

Jednak jest jeden problem z tym testem, jak pokazano tutaj:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-21/output.txt}}
```

Nie możemy zmodyfikować `MockMessenger`, aby śledzić wiadomości, ponieważ
metoda `send` przyjmuje niemutowalną referencję do `self`. Nie możemy również przyjąć
sugestii z tekstu błędu, aby użyć `&mut self` zarówno w metodzie `impl`, jak i
w definicji cechy. Nie chcemy zmieniać cechy `Messenger` tylko dla
celów testowania. Zamiast tego musimy znaleźć sposób, aby nasz kod testowy działał
poprawnie z naszym istniejącym projektem.

To jest sytuacja, w której wewnętrzna mutowalność może pomóc! Przechowamy
`sent_messages` w `RefCell<T>`, a następnie metoda `send` będzie mogła
modyfikować `sent_messages`, aby przechować wiadomości, które widzieliśmy. Listing 15-22 pokazuje,
jak to wygląda.

<Listing number="15-22" file-name="src/lib.rs" caption="Używanie `RefCell<T>` do mutowania wewnętrznej wartości, podczas gdy zewnętrzna wartość jest uważana za niemutowalną">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-22/src/lib.rs:here}}
```

</Listing>

Pole `sent_messages` jest teraz typu `RefCell<Vec<String>>` zamiast
`Vec<String>`. W funkcji `new` tworzymy nową instancję `RefCell<Vec<String>>`
wokół pustego wektora.

Dla implementacji metody `send` pierwszy parametr jest nadal
niemutowalnym pożyczeniem `self`, co pasuje do definicji cechy. Wywołujemy
`borrow_mut` na `RefCell<Vec<String>>` w `self.sent_messages`, aby uzyskać
mutowalną referencję do wartości wewnątrz `RefCell<Vec<String>>`, którą jest
wektor. Następnie możemy wywołać `push` na mutowalnej referencji do wektora, aby śledzić
wiadomości wysłane podczas testu.

Ostatnia zmiana, którą musimy wprowadzić, jest w asercji: Aby zobaczyć, ile elementów jest
w wewnętrznym wektorze, wywołujemy `borrow` na `RefCell<Vec<String>>`, aby uzyskać
niemutowalną referencję do wektora.

Teraz, gdy zobaczyłeś, jak używać `RefCell<T>`, zagłębmy się w to, jak to działa!

<!-- Old headings. Do not remove or links may break. -->

<a id="keeping-track-of-borrows-at-runtime-with-refcellt"></a>

#### Śledzenie pożyczeń w czasie wykonania

Tworząc niemutowalne i mutowalne referencje, używamy składni `&` i `&mut`,
odpowiednio. Z `RefCell<T>` używamy metod `borrow` i `borrow_mut`,
które są częścią bezpiecznego API należącego do `RefCell<T>`.
Metoda `borrow` zwraca typ inteligentnego wskaźnika `Ref<T>`, a `borrow_mut`
zwraca typ inteligentnego wskaźnika `RefMut<T>`. Oba typy implementują `Deref`, więc możemy
traktować je jak zwykłe referencje.

`RefCell<T>` śledzi, ile inteligentnych wskaźników `Ref<T>` i `RefMut<T>`
jest obecnie aktywnych. Za każdym razem, gdy wywołujemy `borrow`, `RefCell<T>`
zwiększa swoją liczbę aktywnych niemutowalnych pożyczeń. Gdy wartość `Ref<T>`
wychodzi poza zakres, liczba niemutowalnych pożyczeń spada o 1. Tak
jak zasady pożyczania w czasie kompilacji, `RefCell<T>` pozwala nam mieć wiele niemutowalnych
pożyczeń lub jedno mutowalne pożyczenie w dowolnym momencie.

Jeśli spróbujemy naruszyć te zasady, zamiast otrzymać błąd kompilatora, jak
byśmy otrzymali z referencjami, implementacja `RefCell<T>` wywoła panikę w
czasie wykonania. Listing 15-23 pokazuje modyfikację implementacji `send` w
Listingu 15-22. Celowo próbujemy utworzyć dwa mutowalne pożyczenia aktywne
dla tego samego zakresu, aby zilustrować, że `RefCell<T>` zapobiega nam robienia tego
w czasie wykonania.

<Listing number="15-23" file-name="src/lib.rs" caption="Tworzenie dwóch mutowalnych referencji w tym samym zakresie, aby zobaczyć, że `RefCell<T>` wywoła panikę">

```rust,ignore,panics
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-23/src/lib.rs:here}}
```

</Listing>

Tworzymy zmienną `one_borrow` dla inteligentnego wskaźnika `RefMut<T>` zwróconego
z `borrow_mut`. Następnie tworzymy kolejne mutowalne pożyczenie w ten sam sposób w
zmiennej `two_borrow`. To tworzy dwie mutowalne referencje w tym samym zakresie,
co nie jest dozwolone. Gdy uruchomimy testy dla naszej biblioteki, kod w Listingu
15-23 skompiluje się bez żadnych błędów, ale test nie przejdzie:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-23/output.txt}}
```

Zauważ, że kod wywołał panikę z komunikatem `already borrowed:
BorrowMutError`. W ten sposób `RefCell<T>` obsługuje naruszenia zasad
pożyczania w czasie wykonania.

Wybór wychwytywania błędów pożyczania w czasie wykonania zamiast w czasie kompilacji, jak
zrobiliśmy tutaj, oznacza, że potencjalnie znajdziesz błędy w swoim kodzie później
w procesie rozwoju: być może dopiero gdy twój kod zostanie wdrożony do
produkcji. Również twój kod poniesie niewielką karę wydajnościową w czasie wykonania w
wyniku śledzenia pożyczeń w czasie wykonania zamiast w czasie kompilacji.
Jednak używanie `RefCell<T>` umożliwia napisanie obiektu mock, który może
modyfikować siebie, aby śledzić wiadomości, które widział, podczas gdy używasz go
w kontekście, gdzie dozwolone są tylko niemutowalne wartości. Możesz użyć `RefCell<T>`
pomimo jego kompromisów, aby uzyskać więcej funkcjonalności niż zwykłe referencje
zapewniają.

<!-- Old headings. Do not remove or links may break. -->

<a id="having-multiple-owners-of-mutable-data-by-combining-rc-t-and-ref-cell-t"></a>
<a id="allowing-multiple-owners-of-mutable-data-with-rct-and-refcellt"></a>

### Pozwalanie na wielu właścicieli mutowalnych danych

Powszechnym sposobem użycia `RefCell<T>` jest w połączeniu z `Rc<T>`. Przypomnij sobie, że
`Rc<T>` pozwala mieć wielu właścicieli niektórych danych, ale daje tylko niemutowalny
dostęp do tych danych. Jeśli masz `Rc<T>`, który przechowuje `RefCell<T>`, możesz
uzyskać wartość, która może mieć wielu właścicieli _i_ którą możesz mutować!

Na przykład przypomnij sobie przykład listy cons w Listingu 15-18, gdzie użyliśmy
`Rc<T>`, aby pozwolić wielu listom dzielić własność innej listy. Ponieważ
`Rc<T>` przechowuje tylko niemutowalne wartości, nie możemy zmienić żadnej z wartości na
liście, gdy je utworzyliśmy. Dodajmy `RefCell<T>` dla jego możliwości
zmiany wartości na listach. Listing 15-24 pokazuje, że używając
`RefCell<T>` w definicji `Cons`, możemy modyfikować wartość przechowywaną we wszystkich
listach.

<Listing number="15-24" file-name="src/main.rs" caption="Używanie `Rc<RefCell<i32>>` do utworzenia `List`, którą możemy mutować">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-24/src/main.rs}}
```

</Listing>

Tworzymy wartość, która jest instancją `Rc<RefCell<i32>>` i przechowujemy ją w
zmiennej o nazwie `value`, abyśmy mogli uzyskać do niej bezpośredni dostęp później. Następnie tworzymy
`List` w `a` z wariantem `Cons`, który przechowuje `value`. Musimy sklonować
`value`, aby zarówno `a`, jak i `value` miały własność wewnętrznej wartości `5`,
zamiast przenosić własność z `value` do `a` lub mieć `a` pożyczające
od `value`.

Opakowujemy listę `a` w `Rc<T>`, aby gdy tworzymy listy `b` i `c`,
obie mogły odwoływać się do `a`, co zrobiliśmy w Listingu 15-18.

Po utworzeniu list w `a`, `b` i `c` chcemy dodać 10 do
wartości w `value`. Robimy to, wywołując `borrow_mut` na `value`, co używa
funkcji automatycznego dereferencjonowania, którą omówiliśmy w ["Gdzie jest operator `->`?"][wheres-the---operator]<!-- ignore --> w Rozdziale 5, aby zdereferencjonować
`Rc<T>` do wewnętrznej wartości `RefCell<T>`. Metoda `borrow_mut` zwraca
inteligentny wskaźnik `RefMut<T>`, i używamy operatora dereferencji na nim i zmieniamy
wewnętrzną wartość.

Gdy drukujemy `a`, `b` i `c`, możemy zobaczyć, że wszystkie mają zmodyfikowaną
wartość `15` zamiast `5`:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-24/output.txt}}
```

Ta technika jest całkiem fajna! Używając `RefCell<T>`, mamy zewnętrznie
niemutowalną wartość `List`. Ale możemy użyć metod na `RefCell<T>`, które zapewniają
dostęp do jego wewnętrznej mutowalności, abyśmy mogli modyfikować nasze dane, gdy
potrzebujemy. Sprawdzenia w czasie wykonania zasad pożyczania chronią nas przed wyścigami danych, i
czasami warto wymienić trochę szybkości na tę elastyczność w naszych strukturach
danych. Zauważ, że `RefCell<T>` nie działa dla kodu wielowątkowego!
`Mutex<T>` to wersja `RefCell<T>` bezpieczna dla wątków, i omówimy
`Mutex<T>` w Rozdziale 16.

[wheres-the---operator]: ch05-03-method-syntax.html#wheres-the---operator
