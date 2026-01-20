## Dodatek D: Przydatne narzędzia deweloperskie

W tym dodatku omawiamy niektóre przydatne narzędzia deweloperskie, które
dostarcza projekt Rust. Przyjrzymy się automatycznemu formatowaniu, szybkim
sposobom stosowania poprawek ostrzeżeń, linterowi i integracji z IDE.

### Automatyczne formatowanie za pomocą `rustfmt`

Narzędzie `rustfmt` przeformatowuje twój kod zgodnie ze stylem kodu społeczności.
Wiele projektów współpracujących używa `rustfmt`, aby zapobiec sporom o to,
jakiego stylu używać podczas pisania w Rust: wszyscy formatują swój kod za
pomocą tego narzędzia.

Instalacje Rusta domyślnie zawierają `rustfmt`, więc powinieneś już mieć programy
`rustfmt` i `cargo-fmt` w swoim systemie. Te dwa polecenia są analogiczne do
`rustc` i `cargo` w tym sensie, że `rustfmt` pozwala na bardziej szczegółową
kontrolę, a `cargo-fmt` rozumie konwencje projektu używającego Cargo. Aby
sformatować dowolny projekt Cargo, wprowadź następujące polecenie:

```console
$ cargo fmt
```

Uruchomienie tego polecenia przeformatowuje cały kod Rusta w bieżącej skrzyni.
Powinno to zmienić tylko styl kodu, a nie semantykę kodu. Aby uzyskać więcej
informacji o `rustfmt`, zobacz [jego dokumentację][rustfmt].

### Napraw swój kod za pomocą `rustfix`

Narzędzie `rustfix` jest dołączone do instalacji Rusta i może automatycznie
naprawiać ostrzeżenia kompilatora, które mają jasny sposób na poprawienie
problemu, który prawdopodobnie jest tym, czego chcesz. Prawdopodobnie widziałeś
już ostrzeżenia kompilatora. Na przykład rozważ ten kod:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
fn main() {
    let mut x = 42;
    println!("{x}");
}
```

Tutaj definiujemy zmienną `x` jako mutowalną, ale nigdy jej faktycznie nie
mutujemy. Rust ostrzega nas o tym:

```console
$ cargo build
   Compiling myprogram v0.1.0 (file:///projects/myprogram)
warning: variable does not need to be mutable
 --> src/main.rs:2:9
  |
2 |     let mut x = 0;
  |         ----^
  |         |
  |         help: remove this `mut`
  |
  = note: `#[warn(unused_mut)]` on by default
```

Ostrzeżenie sugeruje, że usuniemy słowo kluczowe `mut`. Możemy automatycznie
zastosować tę sugestię za pomocą narzędzia `rustfix`, uruchamiając polecenie
`cargo fix`:

```console
$ cargo fix
    Checking myprogram v0.1.0 (file:///projects/myprogram)
      Fixing src/main.rs (1 fix)
    Finished dev [unoptimized + debuginfo] target(s) in 0.59s
```

Gdy ponownie spojrzymy na _src/main.rs_, zobaczymy, że `cargo fix` zmienił kod:

<span class="filename">Nazwa pliku: src/main.rs</span>

```rust
fn main() {
    let x = 42;
    println!("{x}");
}
```

Zmienna `x` jest teraz niemutowalna, a ostrzeżenie już się nie pojawia.

Możesz również użyć polecenia `cargo fix`, aby przenieść swój kod między różnymi
edycjami Rusta. Edycje są omówione w [Dodatku E][editions]<!-- ignore -->.

### Więcej lintów z Clippy

Narzędzie Clippy to zbiór lintów do analizy twojego kodu, dzięki czemu możesz
wyłapać typowe błędy i ulepszyć swój kod Rusta. Clippy jest dołączony do
standardowych instalacji Rusta.

Aby uruchomić linty Clippy na dowolnym projekcie Cargo, wprowadź następujące
polecenie:

```console
$ cargo clippy
```

Na przykład, powiedzmy, że piszesz program, który używa przybliżenia stałej
matematycznej, takiej jak pi, jak robi to ten program:

<Listing file-name="src/main.rs">

```rust
fn main() {
    let x = 3.1415;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

</Listing>

Uruchomienie `cargo clippy` na tym projekcie skutkuje tym błędem:

```text
error: approximate value of `f{32, 64}::consts::PI` found
 --> src/main.rs:2:13
  |
2 |     let x = 3.1415;
  |             ^^^^^^
  |
  = note: `#[deny(clippy::approx_constant)]` on by default
  = help: consider using the constant directly
  = help: for further information visit https://rust-lang.github.io/rust-clippy/master/index.html#approx_constant
```

Ten błąd informuje cię, że Rust ma już zdefiniowaną bardziej precyzyjną stałą
`PI` i że twój program byłby bardziej poprawny, gdybyś użył tej stałej zamiast
przybliżenia. Wtedy zmieniłbyś swój kod, aby używał stałej `PI`.

Następujący kod nie powoduje żadnych błędów ani ostrzeżeń z Clippy:

<Listing file-name="src/main.rs">

```rust
fn main() {
    let x = std::f64::consts::PI;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

</Listing>

Aby uzyskać więcej informacji o Clippy, zobacz [jego dokumentację][clippy].

### Integracja z IDE za pomocą `rust-analyzer`

Aby pomóc w integracji z IDE, społeczność Rusta zaleca używanie
[`rust-analyzer`][rust-analyzer]<!-- ignore -->. To narzędzie to zestaw
narzędzi skoncentrowanych na kompilatorze, które komunikują się za pomocą
[Language Server Protocol][lsp]<!-- ignore -->, który jest specyfikacją dla IDE
i języków programowania do komunikacji ze sobą. Różni klienci mogą używać
`rust-analyzer`, tacy jak [wtyczka Rust analyzer dla Visual Studio
Code][vscode].

Odwiedź [stronę główną][rust-analyzer]<!-- ignore --> projektu `rust-analyzer`,
aby uzyskać instrukcje instalacji, a następnie zainstaluj obsługę serwera
językowego w swoim konkretnym IDE. Twoje IDE zyska możliwości takie jak
autouzupełnianie, przejście do definicji i błędy wbudowane.

[rustfmt]: https://github.com/rust-lang/rustfmt
[editions]: appendix-05-editions.md
[clippy]: https://github.com/rust-lang/rust-clippy
[rust-analyzer]: https://rust-analyzer.github.io
[lsp]: http://langserver.org/
[vscode]: https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer
