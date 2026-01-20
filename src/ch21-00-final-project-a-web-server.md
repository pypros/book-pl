# Projekt końcowy: Budowanie wielowątkowego serwera WWW

To była długa podróż, ale dotarliśmy do końca książki. W tym
rozdziale zbudujemy jeszcze jeden projekt razem, aby zademonstrować niektóre z
koncepcji, które omówiliśmy w końcowych rozdziałach, a także podsumować niektóre wcześniejsze
lekcje.

Dla naszego końcowego projektu stworzymy serwer WWW, który mówi "Hello!" i wygląda jak
Rysunek 21-1 w przeglądarce internetowej.

Oto nasz plan budowania serwera WWW:

1. Nauczyć się trochę o TCP i HTTP.
2. Nasłuchiwać połączeń TCP na gnieździe.
3. Parsować niewielką liczbę żądań HTTP.
4. Utworzyć właściwą odpowiedź HTTP.
5. Poprawić przepustowość naszego serwera za pomocą puli wątków.

<img alt="Zrzut ekranu przeglądarki internetowej odwiedzającej adres 127.0.0.1:8080 wyświetlający stronę internetową z treścią tekstową "Hello! Hi from Rust"" src="img/trpl21-01.png" class="center" style="width: 50%;" />

<span class="caption">Rysunek 21-1: Nasz końcowy wspólny projekt</span>

Zanim zaczniemy, powinniśmy wspomnieć o dwóch szczegółach. Po pierwsze, metoda, której
użyjemy, nie będzie najlepszym sposobem budowania serwera WWW w Ruście. Członkowie społeczności
opublikowali wiele gotowych do produkcji skrzyń dostępnych na
[crates.io](https://crates.io/), które zapewniają bardziej kompletne implementacje serwera WWW i
puli wątków niż te, które zbudujemy. Jednak naszym zamiarem w tym
rozdziale jest pomóc ci się uczyć, a nie iść na łatwiznę. Ponieważ Rust jest
językiem programowania systemów, możemy wybrać poziom abstrakcji, z którym chcemy
pracować, i możemy zejść na niższy poziom niż jest to możliwe lub praktyczne w innych
językach.

Po drugie, nie będziemy tutaj używać async i await. Budowanie puli wątków to
wystarczająco duże wyzwanie samo w sobie, bez dodawania budowania środowiska wykonawczego async!
Jednak zauważymy, jak async i await mogą mieć zastosowanie do niektórych z
tych samych problemów, które zobaczymy w tym rozdziale. Ostatecznie, jak zauważyliśmy w
Rozdziale 17, wiele środowisk wykonawczych async używa pul wątków do zarządzania swoją pracą.

Dlatego napiszemy podstawowy serwer HTTP i pulę wątków ręcznie, abyś
mógł poznać ogólne idee i techniki stojące za skrzyniami, których możesz użyć
w przyszłości.
