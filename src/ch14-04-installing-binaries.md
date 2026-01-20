<!-- Old headings. Do not remove or links may break. -->

<a id="installing-binaries-from-cratesio-with-cargo-install"></a>

## Instalowanie plików binarnych za pomocą `cargo install`

Polecenie `cargo install` pozwala instalować i używać skrzyń binarnych
lokalnie. Nie jest to przeznaczone do zastąpienia pakietów systemowych; ma być
wygodnym sposobem dla programistów Rusta na instalowanie narzędzi, które inni udostępnili na
[crates.io](https://crates.io/)<!-- ignore -->. Zauważ, że możesz instalować tylko
pakiety, które mają cele binarne. _Cel binarny_ to program wykonywalny,
który jest tworzony, jeśli skrzynia ma plik _src/main.rs_ lub inny plik określony
jako binarny, w przeciwieństwie do celu bibliotecznego, który nie jest wykonywalny sam w sobie, ale
nadaje się do włączenia w inne programy. Zazwyczaj skrzynie mają
informacje w pliku README o tym, czy skrzynia jest biblioteką, ma
cel binarny, czy oba.

Wszystkie pliki binarne zainstalowane za pomocą `cargo install` są przechowywane w folderze _bin_
głównego katalogu instalacji. Jeśli zainstalowałeś Rusta używając _rustup.rs_ i nie masz żadnych
niestandardowych konfiguracji, ten katalog będzie *$HOME/.cargo/bin*. Upewnij się, że
ten katalog jest w twoim `$PATH`, aby móc uruchamiać programy, które zainstalowałeś
za pomocą `cargo install`.

Na przykład w Rozdziale 12 wspomnieliśmy, że istnieje implementacja Rusta
narzędzia `grep` o nazwie `ripgrep` do przeszukiwania plików. Aby zainstalować `ripgrep`,
możemy uruchomić następujące:

<!-- manual-regeneration
cargo install something you don't have, copy relevant output below
-->

```console
$ cargo install ripgrep
    Updating crates.io index
  Downloaded ripgrep v14.1.1
  Downloaded 1 crate (213.6 KB) in 0.40s
  Installing ripgrep v14.1.1
--snip--
   Compiling grep v0.3.2
    Finished `release` profile [optimized + debuginfo] target(s) in 6.73s
  Installing ~/.cargo/bin/rg
   Installed package `ripgrep v14.1.1` (executable `rg`)
```

Przedostatnia linia wyjścia pokazuje lokalizację i nazwę
zainstalowanego pliku binarnego, który w przypadku `ripgrep` to `rg`. Dopóki
katalog instalacji jest w twoim `$PATH`, jak wspomniano wcześniej, możesz
następnie uruchomić `rg --help` i zacząć używać szybszego, bardziej rustowego narzędzia do przeszukiwania plików!
