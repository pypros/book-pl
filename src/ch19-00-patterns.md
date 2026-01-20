# Wzorce i dopasowywanie

Wzorce to specjalna składnia w Ruście do dopasowywania do struktury
typów, zarówno złożonych, jak i prostych. Używanie wzorców w połączeniu z wyrażeniami `match`
i innymi konstrukcjami daje ci większą kontrolę nad przepływem sterowania programu.
Wzorzec składa się z pewnej kombinacji następujących elementów:

- Literały
- Destrukturyzowane tablice, enumy, struktury lub krotki
- Zmienne
- Symbole wieloznaczne
- Symbole zastępcze

Niektóre przykładowe wzorce to `x`, `(a, 3)` i `Some(Color::Red)`. W
kontekstach, w których wzorce są ważne, te komponenty opisują kształt
danych. Nasz program następnie dopasowuje wartości do wzorców, aby określić, czy
ma prawidłowy kształt danych, aby kontynuować wykonywanie określonego fragmentu kodu.

Aby użyć wzorca, porównujemy go z pewną wartością. Jeśli wzorzec pasuje do
wartości, używamy części wartości w naszym kodzie. Przypomnij sobie wyrażenia `match` w
Rozdziale 6, które używały wzorców, takie jak przykład maszyny sortującej monety. Jeśli
wartość pasuje do kształtu wzorca, możemy użyć nazwanych części. Jeśli
nie pasuje, kod powiązany ze wzorcem nie zostanie uruchomiony.

Ten rozdział jest referencją dotyczącą wszystkiego, co związane ze wzorcami. Omówimy
ważne miejsca do używania wzorców, różnicę między wzorcami refutable i irrefutable
oraz różne rodzaje składni wzorców, które możesz zobaczyć. Pod koniec
rozdziału będziesz wiedział, jak używać wzorców do wyrażania wielu koncepcji w
jasny sposób.
