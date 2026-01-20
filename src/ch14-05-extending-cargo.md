## Rozszerzanie Cargo za pomocą niestandardowych poleceń

Cargo jest zaprojektowane tak, abyś mógł je rozszerzyć o nowe podpolecenia bez konieczności
jego modyfikowania. Jeśli plik binarny w twoim `$PATH` ma nazwę `cargo-something`, możesz
uruchomić go tak, jakby był podpoleceniem Cargo, uruchamiając `cargo something`. Niestandardowe
polecenia takie jak to są również wymieniane, gdy uruchamiasz `cargo --list`. Możliwość
używania `cargo install` do instalowania rozszerzeń, a następnie uruchamiania ich tak jak
wbudowanych narzędzi Cargo, jest super wygodną zaletą projektu Cargo!

## Podsumowanie

Dzielenie się kodem za pomocą Cargo i [crates.io](https://crates.io/)<!-- ignore --> jest
częścią tego, co sprawia, że ekosystem Rusta jest użyteczny dla wielu różnych zadań.
Biblioteka standardowa Rusta jest mała i stabilna, ale skrzynie są łatwe do udostępniania, używania i
ulepszania w harmonogramie innym niż język. Nie wstydź się
dzielić kodem, który jest dla ciebie użyteczny, na [crates.io](https://crates.io/)<!-- ignore
-->; prawdopodobnie będzie również użyteczny dla kogoś innego!
