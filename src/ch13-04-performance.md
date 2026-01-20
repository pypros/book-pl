<!-- Old headings. Do not remove or links may break. -->

<a id="comparing-performance-loops-vs-iterators"></a>

## Wydajność w pętlach vs. iteratorach

Aby określić, czy używać pętli, czy iteratorów, musisz wiedzieć, która
implementacja jest szybsza: wersja funkcji `search` z jawną
pętlą `for` czy wersja z iteratorami.

Uruchomiliśmy benchmark, ładując całą zawartość _Przygód
Sherlocka Holmesa_ autorstwa Sir Arthura Conana Doyle'a do `String` i szukając
słowa _the_ w zawartości. Oto wyniki benchmarku dla
wersji `search` używającej pętli `for` i wersji używającej iteratorów:

```text
test bench_search_for  ... bench:  19,620,300 ns/iter (+/- 915,700)
test bench_search_iter ... bench:  19,234,900 ns/iter (+/- 657,200)
```

Obie implementacje mają podobną wydajność! Nie będziemy wyjaśniać
kodu benchmarku tutaj, ponieważ celem nie jest udowodnienie, że obie wersje
są równoważne, ale uzyskanie ogólnego wyobrażenia o tym, jak te dwie implementacje
wypadają pod względem wydajności.

Dla bardziej kompleksowego benchmarku powinieneś sprawdzić, używając różnych tekstów o
różnych rozmiarach jako `contents`, różnych słów i słów o różnych długościach
jako `query` oraz wszelkiego rodzaju innych wariantów. Chodzi o to:
Iteratory, mimo że są abstrakcją wysokiego poziomu, są kompilowane do mniej więcej tego
samego kodu, jakbyś napisał kod niższego poziomu samodzielnie. Iteratory są jedną
z _abstrakcji zerowego kosztu_ Rusta, przez co rozumiemy, że używanie abstrakcji
nie nakłada żadnego dodatkowego narzutu w czasie wykonania. Jest to analogiczne do tego, jak Bjarne
Stroustrup, oryginalny projektant i implementator C++, definiuje
zero-overhead w swojej prezentacji ETAPS z 2012 roku "Foundations of C++":

> Ogólnie rzecz biorąc, implementacje C++ przestrzegają zasady zero-overhead: Czego
> nie używasz, za to nie płacisz. I dalej: Czego używasz, nie mógłbyś
> zakodować ręcznie lepiej.

W wielu przypadkach kod Rusta używający iteratorów kompiluje się do tego samego assemblera, który
napisałbyś ręcznie. Optymalizacje takie jak rozwijanie pętli i eliminowanie sprawdzania granic
przy dostępie do tablicy są stosowane i sprawiają, że wynikowy kod jest niezwykle wydajny.
Teraz, gdy to wiesz, możesz używać iteratorów i domknięć bez obaw! Sprawiają,
że kod wydaje się być wyższego poziomu, ale nie nakładają kary wydajnościowej w czasie wykonania
za to.

## Podsumowanie

Domknięcia i iteratory to cechy Rusta zainspirowane pomysłami z programowania funkcyjnego.
Przyczyniają się do zdolności Rusta do jasnego wyrażania
pomysłów wysokiego poziomu przy wydajności niskiego poziomu. Implementacje domknięć i
iteratorów są takie, że wydajność w czasie wykonania nie jest dotknięta. To jest część
celu Rusta, aby dążyć do zapewnienia abstrakcji zerowego kosztu.

Teraz, gdy ulepszyliśmy ekspresywność naszego projektu I/O, spójrzmy na
kilka dodatkowych funkcji `cargo`, które pomogą nam udostępnić projekt
światu.
