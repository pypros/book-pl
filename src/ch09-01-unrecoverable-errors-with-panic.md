## Błędy nieodwracalne z `panic!`

Czasami złe rzeczy dzieją się w twoim kodzie i nie możesz nic z tym zrobić.
W tych przypadkach Rust ma makro `panic!`. Są dwa sposoby spowodowania
paniki w praktyce: przez podjęcie akcji, która powoduje panikę naszego kodu (takiej jak
dostęp do tablicy poza końcem) lub przez jawne wywołanie makra `panic!`.
W obu przypadkach powodujemy panikę w naszym programie. Domyślnie te paniki
wypisują komunikat o niepowodzeniu, odwijają, czyszczą stos i kończą działanie. Przez
zmienną środowiskową możesz również sprawić, że Rust wyświetli stos wywołań, gdy
panika występuje, aby ułatwić wyśledzenie źródła paniki.

> ### Odwijanie stosu lub przerywanie w odpowiedzi na panikę
>
> Domyślnie, gdy panika występuje, program zaczyna _odwijanie_, co oznacza,
> że Rust wraca w górę stosu i czyści dane z każdej funkcji, którą
> napotyka. Jednak cofanie się i czyszczenie to dużo pracy. Rust
> dlatego pozwala ci wybrać alternatywę natychmiastowego _przerywania_,
> które kończy program bez czyszczenia.
>
> Pamięć, której program używał, będzie wtedy musiała być wyczyszczona przez
> system operacyjny. Jeśli w twoim projekcie musisz uczynić wynikowy plik binarny tak
> małym, jak to możliwe, możesz przełączyć się z odwijania na przerywanie przy panice przez
> dodanie `panic = 'abort'` do odpowiednich sekcji `[profile]` w twoim
> pliku _Cargo.toml_. Na przykład, jeśli chcesz przerywać przy panice w trybie release,
> dodaj to:
>
> ```toml
> [profile.release]
> panic = 'abort'
> ```

Spróbujmy wywołać `panic!` w prostym programie:

<Listing file-name="src/main.rs">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-01-panic/src/main.rs}}
```

</Listing>

Gdy uruchomisz program, zobaczysz coś takiego:

```console
{{#include ../listings/ch09-error-handling/no-listing-01-panic/output.txt}}
```

Wywołanie `panic!` powoduje komunikat błędu zawarty w ostatnich dwóch liniach.
Pierwsza linia pokazuje nasz komunikat paniki i miejsce w naszym kodzie źródłowym, gdzie
panika wystąpiła: _src/main.rs:2:5_ wskazuje, że to druga linia,
piąty znak naszego pliku _src/main.rs_.

W tym przypadku wskazana linia jest częścią naszego kodu, a jeśli przejdziemy do tej
linii, zobaczymy wywołanie makra `panic!`. W innych przypadkach wywołanie `panic!` może
być w kodzie, który wywołuje nasz kod, a nazwa pliku i numer linii zgłoszone przez
komunikat błędu będą kodem kogoś innego, gdzie makro `panic!` jest
wywoływane, a nie linią naszego kodu, która ostatecznie doprowadziła do wywołania `panic!`.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-a-panic-backtrace"></a>

Możemy użyć śladu wywołań funkcji, z których przyszło wywołanie `panic!`, aby ustalić
część naszego kodu, która powoduje problem. Aby zrozumieć, jak użyć
śladu wywołań `panic!`, przyjrzyjmy się innemu przykładowi i zobaczmy, jak to wygląda, gdy
wywołanie `panic!` pochodzi z biblioteki z powodu błędu w naszym kodzie zamiast
z naszego kodu wywołującego makro bezpośrednio. Listing 9-1 ma kod, który
próbuje uzyskać dostęp do indeksu w wektorze poza zakresem poprawnych indeksów.

<Listing number="9-1" file-name="src/main.rs" caption="Próba dostępu do elementu poza końcem wektora, co spowoduje wywołanie `panic!`">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-01/src/main.rs}}
```

</Listing>

Tutaj próbujemy uzyskać dostęp do 100. elementu naszego wektora (który jest pod
indeksem 99, ponieważ indeksowanie zaczyna się od zera), ale wektor ma tylko trzy
elementy. W tej sytuacji Rust wywoła panikę. Używanie `[]` ma zwrócić
element, ale jeśli przekażesz niepoprawny indeks, nie ma elementu, który Rust
mógłby tutaj zwrócić, który byłby poprawny.

W C próba odczytu poza końcem struktury danych to niezdefiniowane
zachowanie. Możesz otrzymać cokolwiek jest w lokalizacji pamięci, która
odpowiadałaby temu elementowi w strukturze danych, nawet jeśli pamięć
nie należy do tej struktury. Nazywa się to _nadmiernym odczytem bufora_ i może
prowadzić do luk w bezpieczeństwie, jeśli atakujący jest w stanie manipulować indeksem
w taki sposób, aby odczytać dane, których nie powinien, które są przechowywane po
strukturze danych.

Aby chronić twój program przed tego rodzaju luką, jeśli spróbujesz odczytać
element pod indeksem, który nie istnieje, Rust zatrzyma wykonanie i odmówi
kontynuacji. Spróbujmy i zobaczmy:

```console
{{#include ../listings/ch09-error-handling/listing-09-01/output.txt}}
```

Ten błąd wskazuje na linię 4 naszego _main.rs_, gdzie próbujemy uzyskać dostęp do indeksu
99 wektora w `v`.

Linia `note:` mówi nam, że możemy ustawić zmienną środowiskową `RUST_BACKTRACE`,
aby uzyskać ślad wywołań dokładnie tego, co się stało, aby spowodować błąd.
_Ślad wywołań_ to lista wszystkich funkcji, które zostały wywołane, aby dotrzeć do tego
punktu. Ślady wywołań w Rust działają tak, jak w innych językach: Kluczem do
czytania śladu wywołań jest rozpoczęcie od góry i czytanie, aż zobaczysz pliki, które
napisałeś. To jest miejsce, gdzie problem powstał. Linie powyżej tego miejsca
to kod, który wywołał twój kod; linie poniżej to kod, który wywołał twój
kod. Te linie przed i po mogą zawierać podstawowy kod Rusta, kod biblioteki
standardowej lub crate'y, których używasz. Spróbujmy uzyskać ślad wywołań przez
ustawienie zmiennej środowiskowej `RUST_BACKTRACE` na dowolną wartość oprócz `0`.
Listing 9-2 pokazuje wyjście podobne do tego, co zobaczysz.

<!-- manual-regeneration
cd listings/ch09-error-handling/listing-09-01
RUST_BACKTRACE=1 cargo run
copy the backtrace output below
check the backtrace number mentioned in the text below the listing
-->

<Listing number="9-2" caption="Ślad wywołań wygenerowany przez wywołanie `panic!` wyświetlany, gdy zmienna środowiskowa `RUST_BACKTRACE` jest ustawiona">

```console
$ RUST_BACKTRACE=1 cargo run
thread 'main' panicked at src/main.rs:4:6:
index out of bounds: the len is 3 but the index is 99
stack backtrace:
   0: rust_begin_unwind
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/std/src/panicking.rs:692:5
   1: core::panicking::panic_fmt
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/core/src/panicking.rs:75:14
   2: core::panicking::panic_bounds_check
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/core/src/panicking.rs:273:5
   3: <usize as core::slice::index::SliceIndex<[T]>>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/slice/index.rs:274:10
   4: core::slice::index::<impl core::ops::index::Index<I> for [T]>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/slice/index.rs:16:9
   5: <alloc::vec::Vec<T,A> as core::ops::index::Index<I>>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/alloc/src/vec/mod.rs:3361:9
   6: panic::main
             at ./src/main.rs:4:6
   7: core::ops::function::FnOnce::call_once
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/ops/function.rs:250:5
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
```

</Listing>

To dużo wyjścia! Dokładne wyjście, które zobaczysz, może być różne w zależności
od twojego systemu operacyjnego i wersji Rusta. Aby uzyskać ślady wywołań z tymi
informacjami, symbole debugowania muszą być włączone. Symbole debugowania są włączone
domyślnie podczas używania `cargo build` lub `cargo run` bez flagi `--release`,
jak mamy tutaj.

W wyjściu w Listingu 9-2 linia 6 śladu wywołań wskazuje na linię w naszym
projekcie, która powoduje problem: linia 4 _src/main.rs_. Jeśli nie chcemy,
aby nasz program panikował, powinniśmy rozpocząć nasze śledztwo w lokalizacji wskazanej
przez pierwszą linię wspominającą plik, który napisaliśmy. W Listingu 9-1, gdzie
celowo napisaliśmy kod, który by panikował, sposobem na naprawienie paniki jest nie
żądanie elementu poza zakresem indeksów wektora. Gdy twój kod
panikuje w przyszłości, będziesz musiał ustalić, jaką akcję kod podejmuje
z jakimi wartościami, aby spowodować panikę i co kod powinien zrobić zamiast tego.

Wrócimy do `panic!` i kiedy powinniśmy i nie powinniśmy używać `panic!` do
obsługi warunków błędów w sekcji ["Czy `panic!`, czy nie
`panic!`"][to-panic-or-not-to-panic]<!-- ignore --> później w tym
rozdziale. Następnie przyjrzymy się, jak odzyskać się z błędu używając `Result`.

[to-panic-or-not-to-panic]: ch09-03-to-panic-or-not-to-panic.html#to-panic-or-not-to-panic
