<!-- Old headings. Do not remove or links may break. -->

<a id="using-message-passing-to-transfer-data-between-threads"></a>

## Przesyłanie danych między wątkami za pomocą przekazywania komunikatów

Jednym z coraz bardziej popularnych podejść do zapewnienia bezpiecznej współbieżności jest
przekazywanie komunikatów, gdzie wątki lub aktorzy komunikują się, wysyłając sobie nawzajem komunikaty
zawierające dane. Oto idea w sloganie z [dokumentacji języka Go](https://golang.org/doc/effective_go.html#concurrency):
"Nie komunikuj się przez współdzielenie pamięci; zamiast tego współdziel pamięć przez komunikację."

Aby osiągnąć współbieżność opartą na wysyłaniu komunikatów, biblioteka standardowa Rusta dostarcza
implementację kanałów. _Kanał_ to ogólna koncepcja programistyczna, za pomocą
której dane są wysyłane z jednego wątku do drugiego.

Możesz wyobrazić sobie kanał w programowaniu jako kierunkowy kanał
wody, taki jak strumień lub rzeka. Jeśli włożysz coś takiego jak gumową kaczkę
do rzeki, popłynie ona w dół rzeki do końca drogi wodnej.

Kanał ma dwie połowy: nadajnik i odbiornik. Połowa nadajnika to
lokalizacja w górze rzeki, gdzie wkładasz gumową kaczkę do rzeki, a
połowa odbiornika to miejsce, gdzie gumowa kaczka kończy w dole rzeki. Jedna część twojego
kodu wywołuje metody na nadajniku z danymi, które chcesz wysłać, a
inna część sprawdza koniec odbiorczy pod kątem przychodzących komunikatów. Mówi się, że kanał jest
_zamknięty_, jeśli którakolwiek z połów nadajnika lub odbiornika zostanie usunięta.

Tutaj będziemy pracować nad programem, który ma jeden wątek do generowania wartości i
wysyłania ich w dół kanału, oraz inny wątek, który będzie odbierał wartości i
drukował je. Będziemy wysyłać proste wartości między wątkami za pomocą kanału,
aby zilustrować tę funkcję. Gdy już zaznajomisz się z tą techniką, możesz
użyć kanałów dla dowolnych wątków, które muszą się ze sobą komunikować, takich jak
system czatu lub system, w którym wiele wątków wykonuje części obliczeń i
wysyła części do jednego wątku, który agreguje wyniki.

Najpierw, w Listingu 16-6, utworzymy kanał, ale nie zrobimy z nim nic.
Zauważ, że to się jeszcze nie skompiluje, ponieważ Rust nie może powiedzieć, jakiego typu wartości
chcemy wysyłać przez kanał.

<Listing number="16-6" file-name="src/main.rs" caption="Tworzenie kanału i przypisywanie dwóch połów do `tx` i `rx`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-06/src/main.rs}}
```

</Listing>

Tworzymy nowy kanał za pomocą funkcji `mpsc::channel`; `mpsc` oznacza
_multiple producer, single consumer_ (wielu producentów, jeden konsument). Krótko mówiąc, sposób, w jaki biblioteka standardowa Rusta
implementuje kanały, oznacza, że kanał może mieć wiele końców _wysyłających_, które
produkują wartości, ale tylko jeden koniec _odbierający_, który konsumuje te wartości. Wyobraź sobie
wiele strumieni wpływających razem do jednej dużej rzeki: Wszystko wysłane w dół któregokolwiek
ze strumieni skończy się w jednej rzece na końcu. Zaczniemy od jednego
producenta na razie, ale dodamy wielu producentów, gdy ten przykład
zacznie działać.

Funkcja `mpsc::channel` zwraca krotkę, której pierwszy element to koniec
wysyłający—nadajnik—a drugi element to koniec
odbierający—odbiornik. Skróty `tx` i `rx` są tradycyjnie używane w
wielu dziedzinach dla _transmitter_ (nadajnik) i _receiver_ (odbiornik), odpowiednio, więc nazywamy nasze
zmienne w ten sposób, aby wskazać każdy koniec. Używamy instrukcji `let` z
wzorcem, który destrukturyzuje krotki; omówimy użycie wzorców w
instrukcjach `let` i destrukturyzację w Rozdziale 19. Na razie wiedz, że użycie
instrukcji `let` w ten sposób to wygodne podejście do wyodrębnienia części
krotki zwróconej przez `mpsc::channel`.

Przenieśmy koniec nadawczy do utworzonego wątku i niech wyśle jeden
ciąg znaków, aby utworzony wątek komunikował się z głównym wątkiem, jak
pokazano w Listingu 16-7. To jest jak włożenie gumowej kaczki do rzeki w górze rzeki
lub wysłanie wiadomości czatu z jednego wątku do drugiego.

<Listing number="16-7" file-name="src/main.rs" caption='Przenoszenie `tx` do utworzonego wątku i wysyłanie `"hi"`'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-07/src/main.rs}}
```

</Listing>

Ponownie używamy `thread::spawn` do utworzenia nowego wątku, a następnie używamy `move`,
aby przenieść `tx` do domknięcia, tak aby utworzony wątek posiadał `tx`. Utworzony
wątek musi posiadać nadajnik, aby móc wysyłać komunikaty przez
kanał.

Nadajnik ma metodę `send`, która przyjmuje wartość, którą chcemy wysłać.
Metoda `send` zwraca typ `Result<T, E>`, więc jeśli odbiornik został już
usunięty i nie ma dokąd wysłać wartości, operacja wysyłania zwróci
błąd. W tym przykładzie wywołujemy `unwrap`, aby wywołać panikę w przypadku
błędu. Ale w prawdziwej aplikacji obsłużylibyśmy to odpowiednio: Wróć do
Rozdziału 9, aby przejrzeć strategie właściwej obsługi błędów.

W Listingu 16-8 otrzymamy wartość z odbiornika w głównym wątku. To
jest jak wydobycie gumowej kaczki z wody na końcu rzeki lub
odebranie wiadomości czatu.

<Listing number="16-8" file-name="src/main.rs" caption='Odbieranie wartości `"hi"` w głównym wątku i drukowanie jej'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-08/src/main.rs}}
```

</Listing>

Odbiornik ma dwie przydatne metody: `recv` i `try_recv`. Używamy `recv`,
skrót od _receive_ (odbierz), która zablokuje wykonywanie głównego wątku i będzie czekać,
aż wartość zostanie wysłana w dół kanału. Gdy wartość zostanie wysłana, `recv` zwróci
ją w `Result<T, E>`. Gdy nadajnik się zamknie, `recv` zwróci
błąd, aby zasygnalizować, że nie będzie już więcej wartości.

Metoda `try_recv` nie blokuje, ale zamiast tego zwraca `Result<T, E>`
natychmiast: wartość `Ok` zawierającą komunikat, jeśli jest dostępny, i wartość `Err`,
jeśli nie ma żadnych komunikatów w tym momencie. Używanie `try_recv` jest przydatne, jeśli
ten wątek ma inną pracę do wykonania podczas oczekiwania na komunikaty: Moglibyśmy napisać
pętlę, która wywołuje `try_recv` co jakiś czas, obsługuje komunikat, jeśli jest
dostępny, i w przeciwnym razie wykonuje inną pracę przez chwilę, aż sprawdzi
ponownie.

Użyliśmy `recv` w tym przykładzie dla prostoty; nie mamy żadnej innej pracy
dla głównego wątku do wykonania poza czekaniem na komunikaty, więc blokowanie głównego
wątku jest odpowiednie.

Gdy uruchomimy kod w Listingu 16-8, zobaczymy wartość wydrukowaną z głównego
wątku:

```text
Got: hi
```

Doskonale!

### Kanały i przenoszenie własności

Zasady własności odgrywają kluczową rolę w wysyłaniu komunikatów, ponieważ pomagają ci pisać
bezpieczny, współbieżny kod. Zapobieganie błędom w programowaniu współbieżnym to korzyść
z myślenia o własności w twoich programach Rusta. Zróbmy eksperyment, aby pokazać,
jak kanały i własność współpracują, aby zapobiec problemom: Spróbujemy użyć wartości
`val` w utworzonym wątku _po tym_, jak wysłaliśmy ją w dół kanału. Spróbuj
skompilować kod w Listingu 16-9, aby zobaczyć, dlaczego ten kod nie jest dozwolony.

<Listing number="16-9" file-name="src/main.rs" caption="Próba użycia `val` po wysłaniu jej w dół kanału">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-09/src/main.rs}}
```

</Listing>

Tutaj próbujemy wydrukować `val` po tym, jak wysłaliśmy ją w dół kanału przez `tx.send`.
Pozwolenie na to byłoby złym pomysłem: Gdy wartość została wysłana do innego
wątku, ten wątek mógłby ją zmodyfikować lub usunąć, zanim spróbujemy użyć wartości
ponownie. Potencjalnie modyfikacje innego wątku mogłyby spowodować błędy lub
nieoczekiwane wyniki z powodu niespójnych lub nieistniejących danych. Jednak Rust daje
nam błąd, jeśli spróbujemy skompilować kod w Listingu 16-9:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-09/output.txt}}
```

Nasz błąd współbieżności spowodował błąd czasu kompilacji. Funkcja `send` przejmuje
własność swojego parametru, a gdy wartość jest przenoszona, odbiornik
przejmuje jej własność. To powstrzymuje nas przed przypadkowym użyciem wartości ponownie
po jej wysłaniu; system własności sprawdza, że wszystko jest w porządku.

<!-- Old headings. Do not remove or links may break. -->

<a id="sending-multiple-values-and-seeing-the-receiver-waiting"></a>

### Wysyłanie wielu wartości

Kod w Listingu 16-8 skompilował się i działał, ale nie pokazał nam wyraźnie, że
dwa oddzielne wątki rozmawiały ze sobą przez kanał.

W Listingu 16-10 wprowadziliśmy pewne modyfikacje, które udowodnią, że kod w
Listingu 16-8 działa współbieżnie: Utworzony wątek będzie teraz wysyłał wiele
komunikatów i zatrzymywał się na sekundę między każdym komunikatem.

<Listing number="16-10" file-name="src/main.rs" caption="Wysyłanie wielu komunikatów i zatrzymywanie się między każdym">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-10/src/main.rs}}
```

</Listing>

Tym razem utworzony wątek ma wektor ciągów znaków, które chcemy wysłać do
głównego wątku. Iterujemy po nich, wysyłając każdy indywidualnie, i zatrzymujemy się
między każdym, wywołując funkcję `thread::sleep` z wartością `Duration`
jednej sekundy.

W głównym wątku nie wywołujemy już jawnie funkcji `recv`:
Zamiast tego traktujemy `rx` jako iterator. Dla każdej otrzymanej wartości
drukujemy ją. Gdy kanał jest zamknięty, iteracja się zakończy.

Gdy uruchomisz kod w Listingu 16-10, powinieneś zobaczyć następujące wyjście
z jednosekundową pauzą między każdą linią:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: from
Got: the
Got: thread
```

Ponieważ nie mamy żadnego kodu, który zatrzymuje lub opóźnia w pętli `for` w
głównym wątku, możemy powiedzieć, że główny wątek czeka na otrzymanie wartości od
utworzonego wątku.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-multiple-producers-by-cloning-the-transmitter"></a>

### Tworzenie wielu producentów

Wcześniej wspomnieliśmy, że `mpsc` to akronim od _multiple producer, single
consumer_ (wielu producentów, jeden konsument). Wykorzystajmy `mpsc` i rozszerzmy kod w Listingu 16-10, aby
utworzyć wiele wątków, które wszystkie wysyłają wartości do tego samego odbiornika. Możemy to zrobić,
klonując nadajnik, jak pokazano w Listingu 16-11.

<Listing number="16-11" file-name="src/main.rs" caption="Wysyłanie wielu komunikatów od wielu producentów">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-11/src/main.rs:here}}
```

</Listing>

Tym razem, zanim utworzymy pierwszy utworzony wątek, wywołujemy `clone` na
nadajniku. To da nam nowy nadajnik, który możemy przekazać do pierwszego
utworzonego wątku. Przekazujemy oryginalny nadajnik do drugiego utworzonego wątku.
To daje nam dwa wątki, każdy wysyłający różne komunikaty do jednego odbiornika.

Gdy uruchomisz kod, twoje wyjście powinno wyglądać mniej więcej tak:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: more
Got: from
Got: messages
Got: for
Got: the
Got: thread
Got: you
```

Możesz zobaczyć wartości w innej kolejności, w zależności od twojego systemu. To jest
to, co czyni współbieżność interesującą, a także trudną. Jeśli poeksperymentujesz z
`thread::sleep`, podając różne wartości w różnych wątkach, każde uruchomienie
będzie bardziej niedeterministyczne i będzie tworzyć różne wyjście za każdym razem.

Teraz, gdy przyjrzeliśmy się, jak działają kanały, przyjrzyjmy się innej metodzie
współbieżności.
