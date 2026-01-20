# Obsługa błędów

Błędy są faktem życia w oprogramowaniu, więc Rust ma wiele funkcji do
obsługi sytuacji, w których coś idzie nie tak. W wielu przypadkach Rust wymaga,
abyś uznał możliwość błędu i podjął jakieś działanie, zanim twój
kod się skompiluje. To wymaganie sprawia, że twój program jest bardziej odporny przez zapewnienie,
że odkryjesz błędy i obsłużysz je odpowiednio przed wdrożeniem
kodu do produkcji!

Rust grupuje błędy w dwie główne kategorie: błędy odwracalne i nieodwracalne.
Dla _błędu odwracalnego_, takiego jak błąd _plik nie znaleziony_, najprawdopodobniej
chcemy tylko zgłosić problem użytkownikowi i ponowić operację.
_Błędy nieodwracalne_ są zawsze objawami bugów, takimi jak próba dostępu do
lokalizacji poza końcem tablicy, i dlatego chcemy natychmiast zatrzymać
program.

Większość języków nie rozróżnia między tymi dwoma rodzajami błędów i obsługuje
oba w ten sam sposób, używając mechanizmów takich jak wyjątki. Rust nie ma
wyjątków. Zamiast tego ma typ `Result<T, E>` dla błędów odwracalnych i
makro `panic!`, które zatrzymuje wykonanie, gdy program napotka
błąd nieodwracalny. Ten rozdział omawia najpierw wywoływanie `panic!`, a następnie mówi
o zwracaniu wartości `Result<T, E>`. Dodatkowo zbadamy
rozważania przy decydowaniu, czy próbować odzyskać się z błędu, czy zatrzymać
wykonanie.
