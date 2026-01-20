## Dostosowywanie budowania za pomocą profili wydania

W Rust _profile wydania_ to predefiniowane, konfigurowalne profile z
różnymi konfiguracjami, które pozwalają programiście mieć większą kontrolę nad
różnymi opcjami kompilacji kodu. Każdy profil jest konfigurowany niezależnie od
innych.

Cargo ma dwa główne profile: profil `dev`, którego Cargo używa, gdy uruchamiasz `cargo
build`, i profil `release`, którego Cargo używa, gdy uruchamiasz `cargo build
--release`. Profil `dev` jest zdefiniowany z dobrymi domyślnymi ustawieniami dla rozwoju,
a profil `release` ma dobre domyślne ustawienia dla budowania wydań.

Te nazwy profili mogą być znane z wyjścia twoich budowań:

<!-- manual-regeneration
anywhere, run:
cargo build
cargo build --release
and ensure output below is accurate
-->

```console
$ cargo build
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
$ cargo build --release
    Finished `release` profile [optimized] target(s) in 0.32s
```

`dev` i `release` to te różne profile używane przez kompilator.

Cargo ma domyślne ustawienia dla każdego z profili, które są stosowane, gdy nie
dodałeś jawnie żadnych sekcji `[profile.*]` w pliku _Cargo.toml_ projektu.
Dodając sekcje `[profile.*]` dla dowolnego profilu, który chcesz dostosować,
nadpisujesz dowolny podzbiór domyślnych ustawień. Na przykład, oto domyślne
wartości dla ustawienia `opt-level` dla profili `dev` i `release`:

<span class="filename">Nazwa pliku: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 0

[profile.release]
opt-level = 3
```

Ustawienie `opt-level` kontroluje liczbę optymalizacji, które Rust zastosuje do
twojego kodu, z zakresem od 0 do 3. Stosowanie większej liczby optymalizacji wydłuża
czas kompilacji, więc jeśli jesteś w fazie rozwoju i często kompilujesz swój kod,
będziesz chciał mniej optymalizacji, aby kompilować szybciej, nawet jeśli wynikowy kod
działa wolniej. Domyślny `opt-level` dla `dev` wynosi zatem `0`. Gdy jesteś
gotowy do wydania swojego kodu, najlepiej poświęcić więcej czasu na kompilację. Będziesz
kompilować w trybie wydania tylko raz, ale uruchomisz skompilowany program wiele razy,
więc tryb wydania wymienia dłuższy czas kompilacji na kod, który działa szybciej. Dlatego
domyślny `opt-level` dla profilu `release` wynosi `3`.

Możesz nadpisać domyślne ustawienie, dodając dla niego inną wartość w
_Cargo.toml_. Na przykład, jeśli chcemy użyć poziomu optymalizacji 1 w
profilu rozwojowym, możemy dodać te dwie linie do pliku _Cargo.toml_
naszego projektu:

<span class="filename">Nazwa pliku: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 1
```

Ten kod nadpisuje domyślne ustawienie `0`. Teraz, gdy uruchamiamy `cargo build`,
Cargo użyje domyślnych ustawień dla profilu `dev` plus naszego dostosowania
`opt-level`. Ponieważ ustawiliśmy `opt-level` na `1`, Cargo zastosuje więcej
optymalizacji niż domyślnie, ale nie tyle, co w budowaniu wydania.

Dla pełnej listy opcji konfiguracji i domyślnych ustawień dla każdego profilu zobacz
[dokumentację Cargo](https://doc.rust-lang.org/cargo/reference/profiles.html).
