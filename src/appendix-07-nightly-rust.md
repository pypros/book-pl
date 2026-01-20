## Dodatek G - Jak powstaje Rust i "Nightly Rust"

Ten dodatek dotyczy tego, jak powstaje Rust i jak to wpływa na ciebie jako
programistę Rusta.

### Stabilność bez stagnacji

Jako język, Rust _bardzo_ dba o stabilność twojego kodu. Chcemy, aby Rust był
solidnym fundamentem, na którym możesz budować, a gdyby rzeczy ciągle się
zmieniały, byłoby to niemożliwe. Jednocześnie, jeśli nie możemy eksperymentować
z nowymi funkcjami, możemy nie odkryć ważnych wad aż do momentu po ich wydaniu,
kiedy nie możemy już niczego zmienić.

Naszym rozwiązaniem tego problemu jest to, co nazywamy "stabilnością bez
stagnacji", a naszą przewodnią zasadą jest: nigdy nie powinieneś obawiać się
aktualizacji do nowej wersji stabilnego Rusta. Każda aktualizacja powinna być
bezbolesna, ale powinna również przynosić nowe funkcje, mniej błędów i szybsze
czasy kompilacji.

### Czuu, czuu! Kanały wydań i jazda pociągami

Rozwój Rusta działa według _harmonogramu pociągów_. Oznacza to, że cały rozwój
odbywa się w głównej gałęzi repozytorium Rusta. Wydania podążają za modelem
pociągu wydań oprogramowania, który był używany przez Cisco IOS i inne projekty
oprogramowania. Istnieją trzy _kanały wydań_ dla Rusta:

- Nightly
- Beta
- Stable

Większość programistów Rusta używa głównie kanału stabilnego, ale ci, którzy
chcą wypróbować eksperymentalne nowe funkcje, mogą używać nightly lub beta.

Oto przykład tego, jak działa proces rozwoju i wydawania: załóżmy, że zespół
Rusta pracuje nad wydaniem Rust 1.5. To wydanie miało miejsce w grudniu 2015
roku, ale dostarczy nam realistycznych numerów wersji. Nowa funkcja jest dodawana
do Rusta: nowy commit ląduje w głównej gałęzi. Każdej nocy tworzona jest nowa
wersja nightly Rusta. Każdy dzień jest dniem wydania, a te wydania są tworzone
automatycznie przez naszą infrastrukturę wydań. Więc w miarę upływu czasu nasze
wydania wyglądają tak, raz na noc:

```text
nightly: * - - * - - *
```

Co sześć tygodni nadchodzi czas na przygotowanie nowego wydania! Gałąź `beta`
repozytorium Rusta odgałęzia się od głównej gałęzi używanej przez nightly. Teraz
są dwa wydania:

```text
nightly: * - - * - - *
                     |
beta:                *
```

Większość użytkowników Rusta nie używa aktywnie wydań beta, ale testuje je w
swoich systemach CI, aby pomóc Rustowi odkryć możliwe regresje. W międzyczasie
nadal co noc jest wydanie nightly:

```text
nightly: * - - * - - * - - * - - *
                     |
beta:                *
```

Powiedzmy, że znaleziono regresję. Dobrze, że mieliśmy trochę czasu na
przetestowanie wydania beta, zanim regresja wkradła się do stabilnego wydania!
Poprawka jest stosowana do głównej gałęzi, więc nightly jest naprawiony, a
następnie poprawka jest przenoszona do gałęzi `beta` i tworzone jest nowe
wydanie beta:

```text
nightly: * - - * - - * - - * - - * - - *
                     |
beta:                * - - - - - - - - *
```

Sześć tygodni po utworzeniu pierwszej bety nadchodzi czas na stabilne wydanie!
Gałąź `stable` jest tworzona z gałęzi `beta`:

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |
beta:                * - - - - - - - - *
                                       |
stable:                                *
```

Hura! Rust 1.5 jest gotowy! Jednak zapomnieliśmy o jednej rzeczy: ponieważ
minęło sześć tygodni, potrzebujemy również nowej bety _następnej_ wersji Rusta,
1.6. Więc po tym, jak `stable` odgałęzia się od `beta`, następna wersja `beta`
ponownie odgałęzia się od `nightly`:

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |                         |
beta:                * - - - - - - - - *       *
                                       |
stable:                                *
```

Nazywa się to "modelem pociągu", ponieważ co sześć tygodni wydanie "opuszcza
stację", ale nadal musi odbyć podróż przez kanał beta, zanim dotrze jako
stabilne wydanie.

Rust wydaje nowe wersje co sześć tygodni, jak w zegarku. Jeśli znasz datę
jednego wydania Rusta, możesz znać datę następnego: to sześć tygodni później.
Miłym aspektem posiadania wydań zaplanowanych co sześć tygodni jest to, że
następny pociąg nadjeżdża wkrótce. Jeśli funkcja nie trafi do konkretnego
wydania, nie ma powodu do zmartwień: kolejne następuje w krótkim czasie! To
pomaga zmniejszyć presję, aby wcisnąć potencjalnie niewykończone funkcje tuż
przed terminem wydania.

Dzięki temu procesowi zawsze możesz sprawdzić następną kompilację Rusta i
zweryfikować samodzielnie, że łatwo jest zaktualizować: jeśli wydanie beta nie
działa zgodnie z oczekiwaniami, możesz zgłosić to zespołowi i naprawić to przed
następnym stabilnym wydaniem! Awarie w wydaniu beta są stosunkowo rzadkie, ale
`rustc` to nadal kawałek oprogramowania i błędy istnieją.

### Czas konserwacji

Projekt Rust wspiera najnowszą stabilną wersję. Gdy wydawana jest nowa stabilna
wersja, stara wersja osiąga koniec życia (EOL). Oznacza to, że każda wersja jest
wspierana przez sześć tygodni.

### Niestabilne funkcje

Jest jeszcze jeden haczyk w tym modelu wydań: niestabilne funkcje. Rust używa
techniki zwanej "flagami funkcji", aby określić, które funkcje są włączone w
danym wydaniu. Jeśli nowa funkcja jest w trakcie aktywnego rozwoju, ląduje w
głównej gałęzi, a zatem w nightly, ale za _flagą funkcji_. Jeśli ty, jako
użytkownik, chcesz wypróbować funkcję w trakcie prac, możesz, ale musisz używać
wydania nightly Rusta i oznaczyć swój kod źródłowy odpowiednią flagą, aby się
zgodzić.

Jeśli używasz wydania beta lub stabilnego Rusta, nie możesz używać żadnych flag
funkcji. To jest klucz, który pozwala nam uzyskać praktyczne zastosowanie nowych
funkcji, zanim zadeklarujemy je jako stabilne na zawsze. Ci, którzy chcą
zdecydować się na najnowsze rozwiązania, mogą to zrobić, a ci, którzy chcą
solidnego doświadczenia, mogą trzymać się stabilnej wersji i wiedzieć, że ich
kod się nie zepsuje. Stabilność bez stagnacji.

Ta książka zawiera tylko informacje o stabilnych funkcjach, ponieważ funkcje w
trakcie prac nadal się zmieniają i z pewnością będą się różnić między momentem
napisania tej książki a momentem, gdy zostaną włączone w stabilnych kompilacjach.
Dokumentację funkcji dostępnych tylko w nightly możesz znaleźć online.

### Rustup i rola Rust Nightly

Rustup ułatwia przełączanie się między różnymi kanałami wydań Rusta, globalnie
lub na podstawie projektu. Domyślnie będziesz miał zainstalowany stabilny Rust.
Aby zainstalować nightly, na przykład:

```console
$ rustup toolchain install nightly
```

Możesz zobaczyć wszystkie _toolchainy_ (wydania Rusta i powiązane komponenty),
które masz zainstalowane za pomocą `rustup`. Oto przykład na komputerze z
Windows jednego z autorów:

```powershell
> rustup toolchain list
stable-x86_64-pc-windows-msvc (default)
beta-x86_64-pc-windows-msvc
nightly-x86_64-pc-windows-msvc
```

Jak widać, stabilny toolchain jest domyślny. Większość użytkowników Rusta używa
stabilnej wersji przez większość czasu. Możesz chcieć używać stabilnej wersji
przez większość czasu, ale używać nightly w konkretnym projekcie, ponieważ
zależy ci na najnowszej funkcji. Aby to zrobić, możesz użyć `rustup override` w
katalogu tego projektu, aby ustawić toolchain nightly jako ten, którego `rustup`
powinien używać, gdy jesteś w tym katalogu:

```console
$ cd ~/projects/needs-nightly
$ rustup override set nightly
```

Teraz za każdym razem, gdy wywołujesz `rustc` lub `cargo` wewnątrz
_~/projects/needs-nightly_, `rustup` upewni się, że używasz nightly Rusta,
zamiast domyślnego stabilnego Rusta. To przydaje się, gdy masz wiele projektów
Rusta!

### Proces RFC i zespoły

Jak więc dowiadujesz się o tych nowych funkcjach? Model rozwoju Rusta podąża za
_procesem Request For Comments (RFC)_. Jeśli chciałbyś ulepszenia w Rust, możesz
napisać propozycję, zwaną RFC.

Każdy może pisać RFC, aby ulepszyć Rusta, a propozycje są przeglądane i
omawiane przez zespół Rusta, który składa się z wielu podzespołów tematycznych.
Pełna lista zespołów znajduje się [na stronie internetowej Rusta](https://www.rust-lang.org/governance), która obejmuje zespoły dla
każdego obszaru projektu: projektowanie języka, implementacja kompilatora,
infrastruktura, dokumentacja i więcej. Odpowiedni zespół czyta propozycję i
komentarze, pisze własne komentarze i ostatecznie osiąga konsensus, aby
zaakceptować lub odrzucić funkcję.

Jeśli funkcja zostanie zaakceptowana, otwierane jest zgłoszenie w repozytorium
Rusta i ktoś może ją zaimplementować. Osoba, która ją implementuje, może wcale
nie być osobą, która zaproponowała funkcję! Gdy implementacja jest gotowa,
ląduje w głównej gałęzi za bramką funkcji, jak omówiliśmy w sekcji
["Niestabilne funkcje"](#niestabilne-funkcje)<!-- ignore -->.

Po pewnym czasie, gdy programiści Rusta używający wydań nightly mieli okazję
wypróbować nową funkcję, członkowie zespołu omawiają funkcję, jak sprawdziła się
w nightly, i decydują, czy powinna trafić do stabilnego Rusta, czy nie. Jeśli
decyzja jest pozytywna, bramka funkcji jest usuwana, a funkcja jest teraz
uważana za stabilną! Jedzie pociągami do nowego stabilnego wydania Rusta.
