# Podstawy programowania asynchronicznego: Async, Await, Futures i Streams

Wiele operacji, o które prosimy komputer, może zająć trochę czasu. Byłoby
miło, gdybyśmy mogli robić coś innego, czekając na zakończenie tych
długotrwałych procesów. Nowoczesne komputery oferują dwie techniki
pracy nad więcej niż jedną operacją jednocześnie: równoległość i współbieżność. Logika naszych
programów jest jednak napisana w większości w sposób liniowy. Chcielibyśmy
móc określić operacje, które program powinien wykonać, oraz punkty, w których
funkcja mogłaby się zatrzymać, a inna część programu mogłaby działać zamiast tego,
bez konieczności określania z góry dokładnej kolejności i sposobu, w jaki każdy
fragment kodu powinien działać. _Programowanie asynchroniczne_ to abstrakcja, która pozwala
nam wyrażać nasz kod w kategoriach potencjalnych punktów zatrzymania i ewentualnych wyników,
która zajmuje się szczegółami koordynacji za nas.

Ten rozdział opiera się na użyciu wątków z Rozdziału 16 do równoległości i
współbieżności, wprowadzając alternatywne podejście do pisania kodu: futures Rusta,
strumienie oraz składnię `async` i `await`, które pozwalają nam wyrażać, jak
operacje mogą być asynchroniczne, oraz skrzynie stron trzecich, które implementują
asynchroniczne środowiska wykonawcze: kod, który zarządza i koordynuje wykonywanie
operacji asynchronicznych.

Rozważmy przykład. Powiedzmy, że eksportujesz wideo, które stworzyłeś z rodzinnego
święta, operację, która może zająć od minut do
godzin. Eksport wideo użyje tyle mocy CPU i GPU, ile może. Gdybyś
miał tylko jeden rdzeń CPU, a twój system operacyjny nie zatrzymywał tego eksportu, dopóki
się nie zakończy—to znaczy, gdyby wykonywał eksport _synchronicznie_—nie mógłbyś zrobić
niczego innego na swoim komputerze, gdy to zadanie działało. To byłoby
dość frustrujące doświadczenie. Na szczęście system operacyjny twojego komputera
może i robi to, niewidocznie przerywając eksport wystarczająco często, aby pozwolić ci wykonać inną
pracę jednocześnie.

Teraz powiedzmy, że pobierasz wideo udostępnione przez kogoś innego, co również może zająć
trochę czasu, ale nie zajmuje tyle czasu CPU. W tym przypadku CPU musi
czekać na dane przychodzące z sieci. Chociaż możesz zacząć czytać dane,
gdy zaczną przychodzić, może minąć trochę czasu, zanim wszystkie się pojawią.
Nawet gdy wszystkie dane są obecne, jeśli wideo jest dość duże, może zająć
co najmniej sekundę lub dwie, aby je wszystkie załadować. To może nie brzmieć jak dużo, ale
to bardzo długi czas dla nowoczesnego procesora, który może wykonywać miliardy
operacji co sekundę. Ponownie, twój system operacyjny niewidocznie przerwie
twój program, aby pozwolić CPU wykonać inną pracę podczas oczekiwania na
zakończenie wywołania sieciowego.

Eksport wideo to przykład operacji _związanej z CPU_ lub _związanej z obliczeniami_.
Jest ograniczona przez potencjalną szybkość przetwarzania danych komputera w CPU
lub GPU oraz przez to, ile z tej szybkości może poświęcić na operację. Pobieranie wideo
to przykład operacji _związanej z I/O_, ponieważ jest ograniczona przez szybkość
_wejścia i wyjścia_ komputera; może działać tylko tak szybko, jak dane
mogą być przesyłane przez sieć.

W obu tych przykładach niewidoczne przerwania systemu operacyjnego zapewniają
formę współbieżności. Ta współbieżność dzieje się jednak tylko na poziomie całego
programu: system operacyjny przerywa jeden program, aby pozwolić innym
programom wykonać pracę. W wielu przypadkach, ponieważ rozumiemy nasze programy na
znacznie bardziej szczegółowym poziomie niż system operacyjny, możemy dostrzec
możliwości współbieżności, których system operacyjny nie widzi.

Na przykład, jeśli budujemy narzędzie do zarządzania pobieraniem plików, powinniśmy być
w stanie napisać nasz program tak, aby rozpoczęcie jednego pobierania nie blokowało interfejsu użytkownika,
a użytkownicy powinni móc rozpocząć wiele pobrań jednocześnie. Wiele
API systemu operacyjnego do interakcji z siecią jest jednak _blokujących_;
to znaczy blokują postęp programu, dopóki dane, które przetwarzają, nie są
całkowicie gotowe.

> Uwaga: Tak działa _większość_ wywołań funkcji, jeśli się nad tym zastanowisz. Jednak
> termin _blokujący_ jest zwykle zarezerwowany dla wywołań funkcji, które wchodzą w interakcję z
> plikami, siecią lub innymi zasobami na komputerze, ponieważ są to
> przypadki, w których pojedynczy program skorzystałby na tym, że operacja jest
> _nie_-blokująca.

Moglibyśmy uniknąć blokowania naszego głównego wątku, tworząc dedykowany wątek do
pobierania każdego pliku. Jednak narzut zasobów systemowych używanych przez te
wątki w końcu stałby się problemem. Byłoby lepiej, gdyby wywołanie
nie blokowało w pierwszej kolejności, a zamiast tego moglibyśmy zdefiniować liczbę zadań,
które chcielibyśmy, aby nasz program ukończył, i pozwolić środowisku wykonawczemu wybrać najlepszą
kolejność i sposób ich uruchomienia.

To jest dokładnie to, co daje nam abstrakcja _async_ Rusta (skrót od _asynchronous_).
W tym rozdziale dowiesz się wszystkiego o async, gdy omówimy
następujące tematy:

- Jak używać składni `async` i `await` Rusta i wykonywać funkcje asynchroniczne
  ze środowiskiem wykonawczym
- Jak używać modelu async do rozwiązywania niektórych z tych samych wyzwań, które rozpatrywaliśmy
  w Rozdziale 16
- Jak wielowątkowość i async zapewniają komplementarne rozwiązania, które możesz
  łączyć w wielu przypadkach

Zanim jednak zobaczymy, jak async działa w praktyce, musimy zrobić krótki
objazd, aby omówić różnice między równoległością a współbieżnością.

## Równoległość i współbieżność

Do tej pory traktowaliśmy równoległość i współbieżność jako w większości zamienne. Teraz
musimy rozróżnić je bardziej precyzyjnie, ponieważ różnice
pojawią się, gdy zaczniemy pracować.

Rozważ różne sposoby, w jakie zespół mógłby podzielić pracę nad projektem oprogramowania.
Możesz przypisać jednemu członkowi wiele zadań, przypisać każdemu członkowi jedno zadanie
lub użyć mieszanki obu podejść.

Gdy osoba pracuje nad kilkoma różnymi zadaniami, zanim którekolwiek z nich zostanie
ukończone, jest to _współbieżność_. Jeden sposób implementacji współbieżności jest podobny do
posiadania dwóch różnych projektów wyewidencjonowanych na twoim komputerze, a gdy znudzisz się
lub utkniesz na jednym projekcie, przełączasz się na drugi. Jesteś tylko jedną osobą,
więc nie możesz robić postępów w obu zadaniach dokładnie w tym samym czasie, ale możesz
wykonywać wiele zadań, robiąc postępy w jednym na raz, przełączając się między nimi (zobacz
Rysunek 17-1).

<figure>

<img src="img/trpl17-01.svg" class="center" alt="Diagram z ułożonymi pudełkami oznaczonymi Zadanie A i Zadanie B, z diamentami w nich reprezentującymi podzadania. Strzałki wskazują od A1 do B1, B1 do A2, A2 do B2, B2 do A3, A3 do A4 i A4 do B3. Strzałki między podzadaniami przecinają pudełka między Zadaniem A i Zadaniem B." />

<figcaption>Rysunek 17-1: Przepływ pracy współbieżnej, przełączanie między Zadaniem A i Zadaniem B</figcaption>

</figure>

Gdy zespół dzieli grupę zadań, przypisując każdemu członkowi jedno zadanie
i pracując nad nim samodzielnie, jest to _równoległość_. Każda osoba w zespole może robić
postępy dokładnie w tym samym czasie (zobacz Rysunek 17-2).

<figure>

<img src="img/trpl17-02.svg" class="center" alt="Diagram z ułożonymi pudełkami oznaczonymi Zadanie A i Zadanie B, z diamentami w nich reprezentującymi podzadania. Strzałki wskazują od A1 do A2, A2 do A3, A3 do A4, B1 do B2 i B2 do B3. Żadne strzałki nie przecinają się między pudełkami dla Zadania A i Zadania B." />

<figcaption>Rysunek 17-2: Przepływ pracy równoległej, gdzie praca odbywa się nad Zadaniem A i Zadaniem B niezależnie</figcaption>

</figure>

W obu tych przepływach pracy możesz musieć koordynować między różnymi
zadaniami. Może myślałeś, że zadanie przypisane jednej osobie było całkowicie
niezależne od pracy wszystkich innych, ale w rzeczywistości wymaga, aby inna osoba
w zespole najpierw zakończyła swoje zadanie. Część pracy mogła być wykonana
równolegle, ale część była faktycznie _szeregowa_: mogła się zdarzyć tylko w
serii, jedno zadanie po drugim, jak na Rysunku 17-3.

<figure>

<img src="img/trpl17-03.svg" class="center" alt="Diagram z ułożonymi pudełkami oznaczonymi Zadanie A i Zadanie B, z diamentami w nich reprezentującymi podzadania. W Zadaniu A strzałki wskazują od A1 do A2, od A2 do pary grubych pionowych linii jak symbol 'pauza' i od tego symbolu do A3. W zadaniu B strzałki wskazują od B1 do B2, od B2 do B3, od B3 do A3 i od B3 do B4." />

<figcaption>Rysunek 17-3: Częściowo równoległy przepływ pracy, gdzie praca odbywa się nad Zadaniem A i Zadaniem B niezależnie, dopóki Zadanie A3 nie zostanie zablokowane na wynikach Zadania B3.</figcaption>

</figure>

Podobnie możesz zdać sobie sprawę, że jedno z twoich zadań zależy od innego z
twoich zadań. Teraz twoja współbieżna praca również stała się szeregowa.

Równoległość i współbieżność mogą się również przecinać. Jeśli dowiesz się,
że kolega utknął, dopóki nie zakończysz jednego ze swoich zadań, prawdopodobnie
skupisz wszystkie swoje wysiłki na tym zadaniu, aby "odblokować" swojego kolegę. Ty i twój
współpracownik nie możecie już pracować równolegle, a także nie możecie już
pracować współbieżnie nad własnymi zadaniami.

Ta sama podstawowa dynamika wchodzi w grę z oprogramowaniem i sprzętem. Na maszynie
z jednym rdzeniem CPU, CPU może wykonywać tylko jedną operację na raz, ale
nadal może pracować współbieżnie. Używając narzędzi takich jak wątki, procesy i
async, komputer może zatrzymać jedną aktywność i przełączyć się na inne, zanim
w końcu wróci do tej pierwszej aktywności. Na maszynie z
wieloma rdzeniami CPU może również wykonywać pracę równolegle. Jeden rdzeń może wykonywać
jedno zadanie, podczas gdy inny rdzeń wykonuje zupełnie niepowiązane, a te
operacje faktycznie dzieją się w tym samym czasie.

Uruchamianie kodu async w Ruście zwykle dzieje się współbieżnie. W zależności od
sprzętu, systemu operacyjnego i używanego środowiska wykonawczego async (więcej o
środowiskach wykonawczych async wkrótce), ta współbieżność może również używać równoległości pod
maską.

Teraz zanurzmy się w to, jak programowanie asynchroniczne w Ruście faktycznie działa.
