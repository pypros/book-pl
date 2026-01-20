## Dodatek E: Edycje

W rozdziale 1 widziałeś, że `cargo new` dodaje trochę metadanych do twojego
pliku _Cargo.toml_ dotyczących edycji. Ten dodatek wyjaśnia, co to oznacza!

Język Rust i kompilator mają sześciotygodniowy cykl wydawniczy, co oznacza, że
użytkownicy otrzymują stały strumień nowych funkcji. Inne języki programowania
wydają większe zmiany rzadziej; Rust wydaje mniejsze aktualizacje częściej. Po
pewnym czasie wszystkie te drobne zmiany się sumują. Ale z wydania na wydanie
może być trudno spojrzeć wstecz i powiedzieć: "Wow, między Rust 1.10 a Rust 1.31,
Rust bardzo się zmienił!"

Mniej więcej co trzy lata zespół Rusta tworzy nową _edycję_ Rusta. Każda edycja
łączy funkcje, które zostały wprowadzone, w przejrzysty pakiet z w pełni
zaktualizowaną dokumentacją i narzędziami. Nowe edycje są wydawane jako część
zwykłego sześciotygodniowego procesu wydawniczego.

Edycje służą różnym celom dla różnych osób:

- Dla aktywnych użytkowników Rusta nowa edycja łączy przyrostowe zmiany w
  łatwy do zrozumienia pakiet.
- Dla osób niebędących użytkownikami nowa edycja sygnalizuje, że nastąpiły
  pewne znaczące postępy, które mogą sprawić, że Rust będzie wart ponownego
  spojrzenia.
- Dla osób rozwijających Rusta nowa edycja stanowi punkt zborny dla całego
  projektu.

W momencie pisania tego tekstu dostępne są cztery edycje Rusta: Rust 2015, Rust
2018, Rust 2021 i Rust 2024. Ta książka jest napisana przy użyciu idiomów
edycji Rust 2024.

Klucz `edition` w _Cargo.toml_ wskazuje, której edycji kompilator powinien użyć
dla twojego kodu. Jeśli klucz nie istnieje, Rust używa `2015` jako wartości
edycji ze względu na kompatybilność wsteczną.

Każdy projekt może wybrać edycję inną niż domyślna edycja 2015. Edycje mogą
zawierać niekompatybilne zmiany, takie jak dodanie nowego słowa kluczowego,
które koliduje z identyfikatorami w kodzie. Jednak jeśli nie zdecydujesz się na
te zmiany, twój kod będzie nadal kompilował się, nawet gdy aktualizujesz wersję
kompilatora Rusta, której używasz.

Wszystkie wersje kompilatora Rusta obsługują każdą edycję, która istniała przed
wydaniem tego kompilatora, i mogą łączyć skrzynie dowolnych obsługiwanych edycji
razem. Zmiany edycji wpływają tylko na sposób, w jaki kompilator początkowo
parsuje kod. Dlatego jeśli używasz Rust 2015, a jedna z twoich zależności używa
Rust 2018, twój projekt skompiluje się i będzie mógł używać tej zależności.
Odwrotna sytuacja, w której twój projekt używa Rust 2018, a zależność używa
Rust 2015, również działa.

Aby było jasne: większość funkcji będzie dostępna we wszystkich edycjach.
Programiści używający dowolnej edycji Rusta będą nadal widzieć ulepszenia w
miarę wydawania nowych stabilnych wersji. Jednak w niektórych przypadkach,
głównie gdy dodawane są nowe słowa kluczowe, niektóre nowe funkcje mogą być
dostępne tylko w późniejszych edycjach. Będziesz musiał przełączyć edycje, jeśli
chcesz skorzystać z takich funkcji.

Aby uzyskać więcej szczegółów, zobacz [_The Rust Edition Guide_][edition-guide].
Jest to kompletna książka, która wylicza różnice między edycjami i wyjaśnia, jak
automatycznie zaktualizować swój kod do nowej edycji za pomocą `cargo fix`.

[edition-guide]: https://doc.rust-lang.org/stable/edition-guide
