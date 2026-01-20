# Wprowadzenie

> Uwaga: To wydanie książki jest takie samo jak [The Rust Programming
> Language][nsprust] dostępne w formacie drukowanym i ebook od [No Starch
> Press][nsp].

[nsprust]: https://nostarch.com/rust-programming-language-3rd-edition
[nsp]: https://nostarch.com/

Witaj w _Języku programowania Rust_, książce wprowadzającej do Rusta.
Język programowania Rust pomaga pisać szybsze, bardziej niezawodne oprogramowanie.
Wysoka ergonomia i niska kontrola często są w konflikcie w projektowaniu
języków programowania; Rust rzuca wyzwanie temu konfliktowi. Poprzez równoważenie
potężnej zdolności technicznej i świetnego doświadczenia programisty, Rust daje Ci
opcję kontrolowania niskopoziomowych szczegółów (takich jak użycie pamięci) bez
całego zamieszania tradycyjnie związanego z taką kontrolą.

## Dla kogo jest Rust

Rust jest idealny dla wielu osób z różnych powodów. Przyjrzyjmy się kilku
najważniejszym grupom.

### Zespoły programistów

Rust okazuje się produktywnym narzędziem do współpracy w dużych zespołach
programistów o różnym poziomie wiedzy z programowania systemowego. Kod niskopoziomowy
jest podatny na różne subtelne błędy, które w większości innych języków można
wykryć tylko poprzez obszerne testowanie i staranne przeglądy kodu przez doświadczonych
programistów. W Rust, kompilator pełni rolę strażnika, odmawiając
kompilacji kodu z tymi nieuchwytnym błędami, włączając błędy współbieżności. Pracując
razem z kompilatorem, zespół może spędzić czas skupiając się na logice programu
zamiast ścigać błędy.

Rust również przynosi współczesne narzędzia programistyczne do świata programowania systemowego:

- Cargo, dołączony package manager i narzędzie do budowania, sprawia, że dodawanie,
  kompilowanie i zarządzanie zależnościami jest bezbolesne i spójne w całym
  ekosystemie Rusta.
- Narzędzie formatujące `rustfmt` zapewnia spójny styl kodowania wśród
  programistów.
- Rust Language Server wspiera integrację ze zintegrowanym środowiskiem programistycznym (IDE)
  dla uzupełniania kodu i wbudowanych komunikatów błędów.

Używając tych i innych narzędzi w ekosystemie Rusta, programiści mogą być
produktywni podczas pisania kodu na poziomie systemowym.

### Studenci

Rust jest dla studentów i tych, którzy są zainteresowani nauką o koncepcjach systemowych.
Używając Rusta, wiele osób nauczyło się o tematach takich jak rozwój
systemów operacyjnych. Społeczność jest bardzo przyjazna i chętnie odpowiada
na pytania studentów. Poprzez wysiłki takie jak ta książka, zespoły Rusta chcą
uczynić koncepcje systemowe bardziej dostępnymi dla większej liczby osób, szczególnie tych nowych w
programowaniu.

### Firmy

Setki firm, dużych i małych, używa Rusta w produkcji do różnych
zadań, włączając narzędzia wiersza poleceń, usługi webowe, narzędzia DevOps, urządzenia
wbudowane, analizę i transkodowanie audio i wideo, kryptowaluty,
bioinformatykę, wyszukiwarki, aplikacje Internet of Things, uczenie
maszynowe, a nawet główne części przeglądarki Firefox.

### Programiści Open Source

Rust jest dla ludzi, którzy chcą budować język programowania Rust, społeczność,
narzędzia programistyczne i biblioteki. Chcielibyśmy, abyś przyczynił się do języka
Rust.

### Ludzie, którzy cenią szybkość i stabilność

Rust jest dla ludzi, którzy pragną szybkości i stabilności w języku. Przez szybkość, mamy
na myśli zarówno jak szybko kod Rusta może działać, jak i szybkość, z jaką Rust pozwala
pisać programy. Sprawdzenia kompilatora Rusta zapewniają stabilność poprzez dodawanie funkcji
i refaktoryzację. Jest to w kontraście do kruchego starszego kodu w
językach bez tych sprawdzeń, który programiści często boją się modyfikować. Przez
dążenie do abstrakcji o zerowym koszcie—funkcji wyższego poziomu, które kompilują się do
kodu niższego poziomu tak szybko jak kod napisany ręcznie—Rust stara się uczynić bezpieczny
kod również szybkim kodem.

Język Rust ma nadzieję wspierać również wielu innych użytkowników; ci wymienieni
tutaj to tylko niektórzy z największych interesariuszy. Ogólnie, największą
ambicją Rusta jest wyeliminowanie kompromisów, które programiści akceptowali przez
dekady, poprzez zapewnienie bezpieczeństwa _i_ produktywności, szybkości _i_ ergonomii. Spróbuj
Rusta i zobacz, czy jego wybory działają dla Ciebie.

## Dla kogo jest ta książka

Ta książka zakłada, że napisałeś kod w innym języku programowania, ale
nie robi żadnych założeń o tym, którym. Staraliśmy się uczynić
materiał szeroko dostępnym dla osób z szerokiej różnorodności środowisk programistycznych.
Nie spędzamy dużo czasu mówiąc o tym, czym _jest_ programowanie
lub jak o tym myśleć. Jeśli jesteś całkowicie nowy w programowaniu, lepiej
przeczytaj książkę, która specjalnie zapewnia wprowadzenie do
programowania.

## Jak używać tej książki

Ogólnie, ta książka zakłada, że czytasz ją sekwencyjnie od początku do
końca. Późniejsze rozdziały budują na koncepcjach z wcześniejszych rozdziałów, a wcześniejsze
rozdziały mogą nie zagłębiać się w szczegóły konkretnego tematu, ale powrócą
do tematu w późniejszym rozdziale.

Znajdziesz dwa rodzaje rozdziałów w tej książce: rozdziały koncepcyjne i rozdziały projektowe.
W rozdziałach koncepcyjnych nauczysz się o aspekcie Rusta. W rozdziałach
projektowych zbudujemy małe programy razem, stosując to, czego nauczyłeś się do
tej pory. Rozdział 2, Rozdział 12 i Rozdział 21 to rozdziały projektowe; reszta to
rozdziały koncepcyjne.

**Rozdział 1** wyjaśnia jak zainstalować Rusta, jak napisać program "Hello, world!"
i jak używać Cargo, package managera i narzędzia do budowania Rusta. **Rozdział
2** to praktyczne wprowadzenie do pisania programu w Rust, gdzie zbudujesz
grę zgadywania liczb. Tutaj omawiamy koncepcje na wysokim poziomie, a późniejsze
rozdziały dostarczą dodatkowych szczegółów. Jeśli chcesz zabrudzić ręce
od razu, Rozdział 2 jest miejscem na to. Jeśli jesteś szczególnie
drobiazgowym uczniem, który woli nauczyć się każdego szczegółu przed przejściem do
następnego, możesz pominąć Rozdział 2 i przejść prosto do **Rozdziału 3**, który
omawia funkcje Rusta podobne do tych z innych języków programowania;
następnie możesz wrócić do Rozdziału 2, gdy chcesz popracować nad projektem stosując
szczegóły, których się nauczyłeś.

W **Rozdziale 4** nauczysz się o systemie własności Rusta. **Rozdział 5**
omawia struktury i metody. **Rozdział 6** omawia typy wyliczeniowe, wyrażenia `match`
i konstrukcje przepływu sterowania `if let` i `let...else`. Użyjesz struktur
i typów wyliczeniowych do tworzenia własnych typów.

W **Rozdziale 7** nauczysz się o systemie modułów Rusta i o zasadach prywatności
dla organizowania kodu i jego publicznego interfejsu programowania aplikacji
(API). **Rozdział 8** omawia niektóre popularne struktury danych kolekcji, które
biblioteka standardowa zapewnia: wektory, łańcuchy znaków i mapy haszujące. **Rozdział 9**
bada filozofię i techniki obsługi błędów Rusta.

**Rozdział 10** zagłębia się w typy generyczne, trait i czasy życia, które dają Ci
moc definiowania kodu, który stosuje się do wielu typów. **Rozdział 11** dotyczy
testowania, które nawet z gwarancjami bezpieczeństwa Rusta jest konieczne, aby zapewnić,
że logika Twojego programu jest poprawna. W **Rozdziale 12** zbudujemy naszą własną
implementację podzbioru funkcjonalności z narzędzia wiersza poleceń `grep`,
które wyszukuje tekst w plikach. Do tego użyjemy wielu koncepcji,
które omówiliśmy w poprzednich rozdziałach.

**Rozdział 13** bada domknięcia i iteratory: funkcje Rusta, które pochodzą z
języków programowania funkcyjnego. W **Rozdziale 14** zbadamy Cargo bardziej
szczegółowo i porozmawiamy o najlepszych praktykach dzielenia się bibliotekami z
innymi. **Rozdział 15** omawia inteligentne wskaźniki, które biblioteka standardowa
zapewnia i trait, które umożliwiają ich funkcjonalność.

W **Rozdziale 16** przejdziemy przez różne modele programowania współbieżnego
i porozmawiamy o tym, jak Rust pomaga programować w wielu wątkach
bez obaw. W **Rozdziale 17** budujemy na tym, eksplorując składnię async i
await Rusta, wraz z zadaniami, futures i strumieniami, oraz lekkim
modelem współbieżności, który umożliwiają.

**Rozdział 18** patrzy na to, jak idiomy Rusta porównują się do zasad programowania
obiektowego, które możesz znać. **Rozdział 19** jest referencją o
wzorcach i dopasowywaniu wzorców, które są potężnymi sposobami wyrażania idei
w programach Rust. **Rozdział 20** zawiera smorgasbord zaawansowanych
tematów zainteresowania, włączając niebezpieczny Rust, makra i więcej o czasach życia,
trait, typach, funkcjach i domknięciach.

W **Rozdziale 21** ukończymy projekt, w którym zaimplementujemy
niskopoziomowy wielowątkowy serwer webowy!

Na koniec, niektóre dodatki zawierają użyteczne informacje o języku w
bardziej referencyjnym formacie. **Dodatek A** omawia słowa kluczowe Rusta, **Dodatek
B** omawia operatory i symbole Rusta, **Dodatek C** omawia trait pochodne
zapewniane przez bibliotekę standardową, **Dodatek D** omawia niektóre użyteczne narzędzia
programistyczne, a **Dodatek E** wyjaśnia edycje Rusta. W **Dodatku F** możesz
znaleźć tłumaczenia książki, a w **Dodatku G** omówimy, jak Rust jest
tworzony i czym jest nightly Rust.

Nie ma złego sposobu czytania tej książki: Jeśli chcesz przeskoczyć do przodu, śmiało!
Możesz musieć wrócić do wcześniejszych rozdziałów, jeśli doświadczysz
zamieszania. Ale rób to, co działa dla Ciebie.

<span id="ferris"></span>

Ważną częścią procesu nauki Rusta jest nauka czytania
komunikatów błędów wyświetlanych przez kompilator: Poprowadzą Cię one do działającego kodu.
W związku z tym dostarczymy wiele przykładów, które się nie kompilują wraz z komunikatem błędu,
który kompilator pokaże Ci w każdej sytuacji. Wiedz, że jeśli wprowadzisz
i uruchomisz losowy przykład, może się nie skompilować! Upewnij się, że przeczytałeś
otaczający tekst, aby zobaczyć, czy przykład, który próbujesz uruchomić, ma
zawierać błąd. W większości sytuacji poprowadzimy Cię do poprawnej wersji każdego kodu,
który się nie kompiluje. Ferris również pomoże Ci rozróżnić kod, który nie
ma działać:

| Ferris                                                                                                           | Znaczenie                                          |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| <img src="img/ferris/does_not_compile.svg" class="ferris-explain" alt="Ferris with a question mark"/>            | Ten kod się nie kompiluje!                      |
| <img src="img/ferris/panics.svg" class="ferris-explain" alt="Ferris throwing up their hands"/>                   | Ten kod panikuje!                                |
| <img src="img/ferris/not_desired_behavior.svg" class="ferris-explain" alt="Ferris with one claw up, shrugging"/> | Ten kod nie produkuje pożądanego zachowania. |

W większości sytuacji poprowadzimy Cię do poprawnej wersji każdego kodu, który
się nie kompiluje.

## Kod źródłowy

Pliki źródłowe, z których ta książka jest generowana, można znaleźć na
[GitHub][book].

[book]: https://github.com/rust-lang/book/tree/main/src
