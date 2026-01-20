# Inteligentne wskaźniki

Wskaźnik to ogólna koncepcja zmiennej, która zawiera adres w
pamięci. Ten adres odnosi się do, lub "wskazuje na", jakieś inne dane. Najbardziej
powszechnym rodzajem wskaźnika w Rust jest referencja, o której dowiedziałeś się w
Rozdziale 4. Referencje są oznaczane symbolem `&` i pożyczają wartość, na którą
wskazują. Nie mają żadnych specjalnych możliwości poza odwoływaniem się do
danych i nie mają żadnego narzutu.

_Inteligentne wskaźniki_, z drugiej strony, to struktury danych, które działają jak
wskaźnik, ale mają również dodatkowe metadane i możliwości. Koncepcja
inteligentnych wskaźników nie jest unikalna dla Rusta: Inteligentne wskaźniki powstały w C++ i istnieją
również w innych językach. Rust ma różnorodność inteligentnych wskaźników zdefiniowanych w
bibliotece standardowej, które zapewniają funkcjonalność wykraczającą poza tę zapewnianą przez referencje.
Aby zbadać ogólną koncepcję, przyjrzymy się kilku różnym przykładom
inteligentnych wskaźników, w tym typowi inteligentnego wskaźnika _zliczającego referencje_. Ten
wskaźnik umożliwia pozwolenie danym mieć wielu właścicieli przez śledzenie
liczby właścicieli i, gdy nie pozostają żadni właściciele, czyszczenie danych.

W Rust, z jego koncepcją własności i pożyczania, istnieje dodatkowa
różnica między referencjami a inteligentnymi wskaźnikami: Podczas gdy referencje tylko pożyczają
dane, w wielu przypadkach inteligentne wskaźniki _posiadają_ dane, na które wskazują.

Inteligentne wskaźniki są zazwyczaj implementowane za pomocą struktur. W przeciwieństwie do zwykłej
struktury, inteligentne wskaźniki implementują cechy `Deref` i `Drop`. Cecha `Deref`
pozwala instancji struktury inteligentnego wskaźnika zachowywać się jak referencja,
abyś mógł pisać swój kod tak, aby działał z referencjami lub inteligentnymi
wskaźnikami. Cecha `Drop` pozwala dostosować kod, który jest uruchamiany, gdy
instancja inteligentnego wskaźnika wychodzi poza zakres. W tym rozdziale omówimy
obie te cechy i pokażemy, dlaczego są ważne dla inteligentnych wskaźników.

Biorąc pod uwagę, że wzorzec inteligentnego wskaźnika to ogólny wzorzec projektowy używany
często w Rust, ten rozdział nie obejmie każdego istniejącego inteligentnego wskaźnika. Wiele
bibliotek ma własne inteligentne wskaźniki, a możesz nawet napisać własne. Omówimy
najczęstsze inteligentne wskaźniki w bibliotece standardowej:

- `Box<T>`, do alokowania wartości na stercie
- `Rc<T>`, typ zliczający referencje, który umożliwia wielokrotną własność
- `Ref<T>` i `RefMut<T>`, dostępne przez `RefCell<T>`, typ, który wymusza
  zasady pożyczania w czasie wykonania zamiast w czasie kompilacji

Dodatkowo omówimy wzorzec _wewnętrznej mutowalności_, gdzie niemutowalny
typ udostępnia API do mutowania wewnętrznej wartości. Omówimy również
cykle referencji: jak mogą powodować wycieki pamięci i jak im zapobiegać.

Zanurzmy się!
