<!-- Old headings. Do not remove or links may break. -->

<a id="extensible-concurrency-with-the-sync-and-send-traits"></a>
<a id="extensible-concurrency-with-the-send-and-sync-traits"></a>

## Rozszerzalna współbieżność z `Send` i `Sync`

Co ciekawe, prawie każda funkcja współbieżności, o której rozmawialiśmy do tej pory w
tym rozdziale, była częścią biblioteki standardowej, a nie języka. Twoje
opcje obsługi współbieżności nie są ograniczone do języka lub
biblioteki standardowej; możesz napisać własne funkcje współbieżności lub użyć tych
napisanych przez innych.

Jednak wśród kluczowych koncepcji współbieżności, które są osadzone w języku,
a nie w bibliotece standardowej, są cechy `std::marker` `Send` i `Sync`.

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-transference-of-ownership-between-threads-with-send"></a>

### Przenoszenie własności między wątkami

Cecha znacznikowa `Send` wskazuje, że własność wartości typu
implementującego `Send` może być przenoszona między wątkami. Prawie każdy typ Rusta
implementuje `Send`, ale są pewne wyjątki, w tym `Rc<T>`: To
nie może implementować `Send`, ponieważ gdybyś sklonował wartość `Rc<T>` i spróbował
przenieść własność klonu do innego wątku, oba wątki mogłyby aktualizować
licznik referencji w tym samym czasie. Z tego powodu `Rc<T>` jest zaimplementowany
do użycia w sytuacjach jednowątkowych, gdzie nie chcesz płacić
kary wydajnościowej za bezpieczeństwo wątków.

Dlatego system typów Rusta i ograniczenia cech zapewniają, że nigdy nie możesz
przypadkowo wysłać wartości `Rc<T>` między wątkami w sposób niebezpieczny. Gdy próbowaliśmy to zrobić
w Listingu 16-14, otrzymaliśmy błąd `` the trait `Send` is not implemented
for `Rc<Mutex<i32>>` ``. Gdy przełączyliśmy się na `Arc<T>`, który implementuje
`Send`, kod się skompilował.

Każdy typ złożony całkowicie z typów `Send` jest automatycznie oznaczony jako `Send`
również. Prawie wszystkie typy prymitywne są `Send`, z wyjątkiem surowych wskaźników, które
omówimy w Rozdziale 20.

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-access-from-multiple-threads-with-sync"></a>

### Dostęp z wielu wątków

Cecha znacznikowa `Sync` wskazuje, że jest bezpieczne, aby typ implementujący
`Sync` był referencjonowany z wielu wątków. Innymi słowy, każdy typ `T`
implementuje `Sync`, jeśli `&T` (niezmienna referencja do `T`) implementuje `Send`,
co oznacza, że referencja może być bezpiecznie wysłana do innego wątku. Podobnie do `Send`,
typy prymitywne wszystkie implementują `Sync`, a typy złożone całkowicie z typów, które
implementują `Sync`, również implementują `Sync`.

Inteligentny wskaźnik `Rc<T>` również nie implementuje `Sync` z tych samych powodów,
dla których nie implementuje `Send`. Typ `RefCell<T>` (o którym rozmawialiśmy
w Rozdziale 15) i rodzina powiązanych typów `Cell<T>` nie implementują
`Sync`. Implementacja sprawdzania pożyczania, którą `RefCell<T>` wykonuje w czasie wykonywania,
nie jest bezpieczna dla wątków. Inteligentny wskaźnik `Mutex<T>` implementuje `Sync` i może być
używany do współdzielenia dostępu z wieloma wątkami, jak widziałeś w ["Współdzielony dostęp do
`Mutex<T>`"][shared-access]<!-- ignore -->.

### Ręczne implementowanie `Send` i `Sync` jest niebezpieczne

Ponieważ typy złożone całkowicie z innych typów, które implementują cechy `Send` i
`Sync`, również automatycznie implementują `Send` i `Sync`, nie musimy
implementować tych cech ręcznie. Jako cechy znacznikowe nie mają nawet żadnych
metod do zaimplementowania. Są po prostu przydatne do egzekwowania niezmienników związanych z
współbieżnością.

Ręczne implementowanie tych cech wymaga implementowania niebezpiecznego kodu Rusta.
Porozmawiamy o używaniu niebezpiecznego kodu Rusta w Rozdziale 20; na razie ważna
informacja jest taka, że budowanie nowych typów współbieżnych, które nie są zbudowane z części `Send` i
`Sync`, wymaga starannego przemyślenia, aby utrzymać gwarancje bezpieczeństwa. ["The
Rustonomicon"][nomicon] ma więcej informacji o tych gwarancjach i jak je
utrzymać.

## Podsumowanie

To nie jest ostatni raz, gdy zobaczysz współbieżność w tej książce: Następny rozdział
koncentruje się na programowaniu asynchronicznym, a projekt w Rozdziale 21 będzie używał
koncepcji z tego rozdziału w bardziej realistycznej sytuacji niż mniejsze
przykłady omówione tutaj.

Jak wspomniano wcześniej, ponieważ bardzo niewiele z tego, jak Rust obsługuje współbieżność, jest
częścią języka, wiele rozwiązań współbieżności jest implementowanych jako skrzynie.
Ewoluują one szybciej niż biblioteka standardowa, więc upewnij się, że szukasz
online najnowszych, najnowocześniejszych skrzyń do użycia w sytuacjach
wielowątkowych.

Biblioteka standardowa Rusta dostarcza kanały do przekazywania komunikatów i typy
inteligentnych wskaźników, takie jak `Mutex<T>` i `Arc<T>`, które są bezpieczne do użycia w
kontekstach współbieżnych. System typów i sprawdzanie pożyczania zapewniają, że
kod używający tych rozwiązań nie skończy się wyścigami danych lub nieważnymi referencjami.
Gdy twój kod się skompiluje, możesz być pewien, że będzie szczęśliwie
działał na wielu wątkach bez rodzajów trudnych do wyśledzenia błędów powszechnych w
innych językach. Programowanie współbieżne nie jest już koncepcją, której należy się bać:
Idź naprzód i uczyń swoje programy współbieżnymi, bez obaw!

[shared-access]: ch16-03-shared-state.html#shared-access-to-mutext
[nomicon]: ../nomicon/index.html
