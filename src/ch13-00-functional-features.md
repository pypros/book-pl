# Funkcjonalne cechy języka: Iteratory i domknięcia

Projekt Rusta czerpał inspirację z wielu istniejących języków i
technik, a jednym z istotnych wpływów jest _programowanie funkcyjne_.
Programowanie w stylu funkcyjnym często obejmuje używanie funkcji jako wartości przez
przekazywanie ich w argumentach, zwracanie ich z innych funkcji, przypisywanie ich
do zmiennych do późniejszego wykonania i tak dalej.

W tym rozdziale nie będziemy debatować nad kwestią tego, czym programowanie funkcyjne jest lub
nie jest, ale zamiast tego omówimy niektóre cechy Rusta, które są podobne do
cech w wielu językach często określanych jako funkcyjne.

Dokładniej, omówimy:

- _Domknięcia_, konstrukcję podobną do funkcji, którą możesz przechować w zmiennej
- _Iteratory_, sposób przetwarzania serii elementów
- Jak używać domknięć i iteratorów do ulepszenia projektu I/O z Rozdziału 12
- Wydajność domknięć i iteratorów (ostrzeżenie: Są szybsze, niż
  możesz myśleć!)

Omówiliśmy już niektóre inne cechy Rusta, takie jak dopasowywanie wzorców i
enumy, które również są pod wpływem stylu funkcyjnego. Ponieważ opanowanie
domknięć i iteratorów jest ważną częścią pisania szybkiego, idiomatycznego kodu
Rusta, poświęcimy im cały ten rozdział.
