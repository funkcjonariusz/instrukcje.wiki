Funkcjonariusz bywa porównywany do znanego i popularnego wśród służb specjalnych systemu <a href="https://payload.pl/czy-pegasus-jest-w-stanie-dalej-dzialac/">Pegasus</a>. W tym artykule postaramy się, nie wchodząc zbyt mocno w szczegóły techniczne, rzetelnie porównać funkcjonalności obu systemów od strony czysto użytkowej.

Pegasusa na poziomie technicznym można podzielić na kilkadziesiąt osobnych modułów funkcjonalnych (głównie związanych ze zdalną infekcją oraz późniejszą analizą działań ofiary). Z punktu widzenia szeregowego operatora, można go jednak podzielić na 5 bloków funkcjonalnych:

<img src="https://payload.pl/wp-content/uploads/2022/01/pegasus-drawio-pl.png">

## Zdalna infekcja

Możliwość w pełni zdalnej infekcji telefonów jest tak naprawdę główną przewagą konkurencyjną Pegasusa i powodem, dla którego używany jest właśnie on, a nie inne narzędzia, wyposażone w dużo lepszą analitykę dowodów (zwłaszcza, że Pegasus obsługuje tylko telefony i w ogóle nie da się połączyć w żadnym narzędziu dowodów pozyskanych z telefonu i komputera ofiary).

## Lokalna infekcja

Funkcjonariusz umożliwia [lokalną infekcję telefonów, nośników luzem, jak i komputerów](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Modyfikacja-systemu-plikow). Należy jednak pamiętać, że użycie tej funkcjonalności na terenie Polski możliwe jest w zasadzie tylko i wyłącznie w celach testowych (laboratoryjnych, ćwiczebnych). Funkcjonalność ta została stworzona wyłącznie na potrzeby zagraniczne, dla oryginalnego projektu <a href="https://drivebadger.com/">Drive Badger</a>, do użycia:

- w krajach (np. Brazylia, Wietnam, Chiny itd.), w których jest to dopuszczalne przez lokalne prawo
- przez służby specjalne, poza terytorium Polski, wobec obcokrajowców

Z tego też powodu funkcjonalność ta nie będzie szerzej omawiana, poprzestańmy tylko na stwierdzeniu, że wg naszej wiedzy, Funkcjonariusz realizuje lokalną infekcję sprawniej, niż wersja Pegasusa z 2016 roku (wówczas to wyciekły informacje nt. jego funkcjonalności).

