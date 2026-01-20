## Łączenie wszystkiego: Futures, zadania i wątki

Jak widzieliśmy w [Rozdziale 16][ch16]<!-- ignore -->, wątki zapewniają jedno podejście do
współbieżności. Widzieliśmy inne podejście w tym rozdziale: używanie async z
futures i strumieniami. Jeśli zastanawiasz się, kiedy wybrać jedną metodę zamiast drugiej,
odpowiedź brzmi: to zależy! I w wielu przypadkach wybór nie jest wątkami _lub_
async, ale raczej wątkami _i_ async.

Wiele systemów operacyjnych dostarcza modele współbieżności oparte na wątkach od
dziesięcioleci, a wiele języków programowania je obsługuje w rezultacie. Jednak
te modele nie są pozbawione kompromisów. W wielu systemach operacyjnych używają
sporo pamięci dla każdego wątku. Wątki są również opcją tylko wtedy, gdy
twój system operacyjny i sprzęt je obsługują. W przeciwieństwie do głównych komputerów stacjonarnych i
mobilnych, niektóre systemy wbudowane w ogóle nie mają systemu operacyjnego, więc również
nie mają wątków.

Model async zapewnia inny—i ostatecznie komplementarny—zestaw
kompromisów. W modelu async operacje współbieżne nie wymagają własnych
wątków. Zamiast tego mogą działać na zadaniach, jak gdy użyliśmy `trpl::spawn_task`, aby
rozpocząć pracę z funkcji synchronicznej w sekcji o strumieniach. Zadanie jest
podobne do wątku, ale zamiast być zarządzane przez system operacyjny, jest
zarządzane przez kod na poziomie biblioteki: środowisko wykonawcze.

Jest powód, dla którego API do tworzenia wątków i tworzenia zadań są tak
podobne. Wątki działają jako granica dla zestawów operacji synchronicznych;
współbieżność jest możliwa _między_ wątkami. Zadania działają jako granica dla zestawów
operacji _asynchronicznych_; współbieżność jest możliwa zarówno _między_, jak i _wewnątrz_
zadań, ponieważ zadanie może przełączać się między futures w swoim ciele. Na koniec futures
są najbardziej szczegółową jednostką współbieżności Rusta, a każde future może reprezentować
drzewo innych futures. Środowisko wykonawcze—konkretnie jego executor—zarządza zadaniami,
a zadania zarządzają futures. Pod tym względem zadania są podobne do lekkich,
zarządzanych przez środowisko wykonawcze wątków z dodatkowymi możliwościami, które pochodzą z bycia zarządzanymi przez
środowisko wykonawcze zamiast przez system operacyjny.

To nie oznacza, że zadania async są zawsze lepsze niż wątki (lub odwrotnie).
Współbieżność z wątkami jest pod pewnymi względami prostszym modelem programowania
niż współbieżność z `async`. To może być siłą lub słabością. Wątki są
nieco "wystrzeli i zapomnij"; nie mają natywnego odpowiednika future, więc po prostu
działają do zakończenia bez przerywania, z wyjątkiem samego systemu
operacyjnego.

I okazuje się, że wątki i zadania często działają
bardzo dobrze razem, ponieważ zadania mogą (przynajmniej w niektórych środowiskach wykonawczych) być przenoszone
między wątkami. W rzeczywistości pod maską środowisko wykonawcze, którego używaliśmy—
w tym funkcje `spawn_blocking` i `spawn_task`—jest domyślnie wielowątkowe!
Wiele środowisk wykonawczych używa podejścia zwanego _work stealing_ (kradzież pracy), aby
transparentnie przenosić zadania między wątkami, w oparciu o to, jak wątki są
obecnie wykorzystywane, aby poprawić ogólną wydajność systemu. To
podejście faktycznie wymaga wątków _i_ zadań, a zatem futures.

Myśląc o tym, której metody użyć, rozważ te zasady:

- Jeśli praca jest _bardzo równoległa_ (to znaczy związana z CPU), taka jak przetwarzanie
  wielu danych, gdzie każda część może być przetwarzana oddzielnie, wątki są
  lepszym wyborem.
- Jeśli praca jest _bardzo współbieżna_ (to znaczy związana z I/O), taka jak obsługa
  komunikatów z wielu różnych źródeł, które mogą przychodzić w różnych
  odstępach lub z różnymi szybkościami, async jest lepszym wyborem.

A jeśli potrzebujesz zarówno równoległości, jak i współbieżności, nie musisz wybierać
między wątkami a async. Możesz ich używać razem swobodnie, pozwalając każdemu
grać rolę, w której jest najlepszy. Na przykład Listing 17-25 pokazuje dość powszechny
przykład tego rodzaju mieszanki w rzeczywistym kodzie Rusta.

<Listing number="17-25" caption="Wysyłanie komunikatów z kodem blokującym w wątku i oczekiwanie na komunikaty w bloku async" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-25/src/main.rs:all}}
```

</Listing>

Zaczynamy od utworzenia kanału async, następnie tworzymy wątek, który przejmuje
własność strony nadawczej kanału, używając słowa kluczowego `move`. W
wątku wysyłamy liczby od 1 do 10, śpiąc przez sekundę między
każdą. Na koniec uruchamiamy future utworzone z blokiem async przekazanym do
`trpl::block_on`, tak jak robiliśmy przez cały rozdział. W tym future oczekujemy
na te komunikaty, tak jak w innych przykładach przekazywania komunikatów, które
widzieliśmy.

Aby wrócić do scenariusza, którym otworzyliśmy rozdział, wyobraź sobie uruchamianie zestawu
zadań kodowania wideo za pomocą dedykowanego wątku (ponieważ kodowanie wideo jest
związane z obliczeniami), ale powiadamianie interfejsu użytkownika, że te operacje są zakończone, za pomocą
kanału async. Istnieją niezliczone przykłady tego rodzaju kombinacji w
rzeczywistych przypadkach użycia.

## Podsumowanie

To nie jest ostatni raz, gdy zobaczysz współbieżność w tej książce. Projekt w
[Rozdziale 21][ch21]<!-- ignore --> zastosuje te koncepcje w bardziej realistycznej
sytuacji niż prostsze przykłady omówione tutaj i porówna rozwiązywanie problemów
z wątkami versus zadaniami i futures bardziej bezpośrednio.

Bez względu na to, które z tych podejść wybierzesz, Rust daje ci narzędzia, których
potrzebujesz, aby pisać bezpieczny, szybki, współbieżny kod—czy to dla serwera internetowego o wysokiej przepustowości,
czy dla wbudowanego systemu operacyjnego.

Następnie porozmawiamy o idiomatycznych sposobach modelowania problemów i strukturyzowania rozwiązań,
gdy twoje programy Rusta stają się większe. Ponadto omówimy, jak idiomy Rusta
odnoszą się do tych, które możesz znać z programowania obiektowego.

[ch16]: http://localhost:3000/ch16-00-concurrency.html
[combining-futures]: ch17-03-more-futures.html#building-our-own-async-abstractions
[streams]: ch17-04-streams.html#composing-streams
[ch21]: ch21-00-final-project-a-web-server.html
