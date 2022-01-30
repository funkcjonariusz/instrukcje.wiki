Funkcjonariusz bywa porównywany do znanego i popularnego wśród służb specjalnych systemu [Pegasus](https://payload.pl/czy-pegasus-jest-w-stanie-dalej-dzialac/). W tym artykule postaramy się, nie wchodząc zbyt mocno w szczegóły techniczne, rzetelnie porównać funkcjonalności obu systemów od strony czysto użytkowej.

Pegasusa [na poziomie technicznym](https://tinyurl.com/pegasus-vs) można podzielić na kilkadziesiąt osobnych modułów funkcjonalnych (głównie związanych ze zdalną infekcją oraz późniejszą analizą działań ofiary). Z punktu widzenia szeregowego operatora, można go jednak podzielić na 5 bloków funkcjonalnych:

<img src="https://payload.pl/wp-content/uploads/2022/01/pegasus-drawio-pl.png">

## 1. Zdalna infekcja

Możliwość w pełni zdalnej infekcji telefonów jest tak naprawdę główną przewagą konkurencyjną Pegasusa i powodem, dla którego używany jest właśnie on, a nie inne narzędzia, wyposażone w dużo lepszą analitykę dowodów (zwłaszcza, że Pegasus obsługuje tylko telefony i w ogóle nie da się połączyć w żadnym narzędziu dowodów pozyskanych z telefonu i komputera ofiary).

## 2. Lokalna infekcja

Funkcjonariusz umożliwia [lokalną infekcję telefonów, nośników luzem, jak i komputerów](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Modyfikacja-systemu-plikow), a więc np.:

- podkładanie plików mogących stanowić materiał dowodowy (po ich znalezieniu już "oficjalnie")
- podkładanie dowolnych innych plików - np. zdjęć sugerujących zdradę małżeńską itp.
- wgrywanie wszelkiego rodzaju backdoorów, [kluczy pozwalających na dostęp zdalny](https://github.com/drivebadger/injectors-playground/tree/master/luks), podmianę lokalnych haseł itp.
- wgrywanie oprogramowania typu spyware, pozwalającego otrzymywać dane z urządzenia również w przyszłości

Należy jednak pamiętać, że użycie tej funkcjonalności na terenie Polski możliwe jest w zasadzie tylko i wyłącznie w celach testowych (laboratoryjnych, ćwiczebnych). Funkcjonalność ta została stworzona wyłącznie na potrzeby zagraniczne, dla oryginalnego projektu [Drive Badger](https://drivebadger.com/), do użycia:

- w krajach (np. Brazylia, Wietnam, Chiny itd.), w których jest to dopuszczalne przez lokalne prawo
- przez służby specjalne, poza terytorium Polski, wobec obcokrajowców

Z tego też powodu funkcjonalność ta nie będzie szerzej omawiana, poprzestańmy tylko na stwierdzeniu, że wg naszej wiedzy, Funkcjonariusz realizuje lokalną infekcję telefonów (zwłaszcza Androida) sprawniej, niż wersja Pegasusa z 2016 roku (wówczas to wyciekły informacje nt. jego funkcjonalności - całkiem możliwe, że od tego czasu sytuacja uległa zmianie).

## 3. Eksfiltracja danych

O ile siłą Pegasusa jest zdalna infekcja, o tyle **główną siłą Funkcjonariusza jest właśnie wydajny silnik eksfiltracji danych**, obsługujący różne metody [szyfrowania dysków twardych](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow) (w tym automatyczne dopasowywanie [dostarczonych kluczy](Konfigurowanie-kluczy-szyfrujacych)).

Cała operacja eksfiltracji jest w pełni zautomatyzowana, a kopiowanie danych oparte jest o ponad 400 unikalnych [reguł wykluczających](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Konfiguracja) (dla różnych [systemów operacyjnych](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Wspierane-systemy-operacyjne), zarówno dla [telefonów](https://github.com/funkcjonariusz/mobilny/wiki/Testowane-systemy) jak i [komputerów](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Komputery-testowe)), które redukują ilość danych do skopiowania (na komputerach biurowych z Windows średnio o ok. 95%, na komórkach to bardzo mocno zależy od charakteru danych na konkretnym telefonie).

## 4. Analiza i korelacja danych, zarządzanie cyfrowymi dowodami

Elementem Pegasusa jest dostępny z poziomu przeglądarki panel, za pomocą którego można przeglądać wybrane aspekty działania telefonu ofiary - np. przeglądać zdjęcia, listy rozmów, treści SMS-ów, wpisy w synchronizowanych kalendarzach Google Calendar itd.

Funkcjonariusz w założeniu skupia się na **szybkim pozbawieniu ofiary kontroli nad jej danymi** - a pozyskane dane [układa na docelowych dyskach](https://github.com/funkcjonariusz/mobilny/wiki/Przechowywanie-danych) w taki sposób, aby można było łatwo prowadzić ich analitykę z użyciem wybranych narzędzi z zakresu tzw. computer forensic (do analizy danych, korelowania różnych fragmentów i pracy na zestawach dowodów cyfrowych).

### Jakich konkretnie narzędzi warto spróbować?

Pomijamy tutaj narzędzia, które:
- nie mają wersji open source, darmowej, darmowej do użytku prywatnego, trial, albo choćby komercyjnej-możliwej do użycia jednorazowo za racjonalną cenę
- potrafią działać tylko i wyłącznie:
   - w oryginalnej sieci (np. analizatory ruchu sieciowego typu Wireshark)
   - na oryginalnym komputerze (np. analizatory RAM typu [Volatility Framework](https://www.volatilityfoundation.org/releases) czy świetne skądinąd narzędzia [Nirsoft](https://www.nirsoft.net/)),
   - na obrazie blokowym dysku (np. wszelkiego rodzaju narzędzia do odzyskiwania plików usuniętych)

#### Magnet AXIOM

To zdecydowany lider wśród narzędzi do analityki śledczej. [Pakiet ten](https://www.magnetforensics.com/products/magnet-axiom/) składa się z dwóch osobnych narzędzi: [Process i Examine](https://support.magnetforensics.com/s/product-documentation) (w jednym operujesz na materiałach źródłowych, w drugim prowadzisz analitykę dowodów - oczywiście ma to sens w przypadku formalnego śledztwa, a nie zbierania wiedzy operacyjnej). AXIOM wprawdzie skupia się głównie na platformie Windows i pozyskiwaniu dowodów z komputerów stacjonarnych - ale już praca na tych dowodach dotyczy wszystkich platform.

AXIOM jest narzędziem płatnym - dostępna jest wersja trial (dostęp do niej wymaga jednak wcześniejszej weryfikacji potencjalnego klienta przez producenta), jak również w Internecie można znaleźć "złamane" starsze wersje 4.10.0.23663 i 3.11.0.19007 **bez malware**.

#### Paraben E3

Drugim z komercyjnych narzędzi, naszym zdaniem nawet przewyższającym AXIOM (zwłaszcza w przypadku obróbki platform innych niż Windows, w tym urządzeń Apple), jest Paraben E3, który posiada [darmową wersję](https://paraben.com/free-dfir-tools/), wprawdzie ograniczoną funkcjonalnie, ale nadal bardzo przydatną przy pracy z telefonami.

W przeciwieństwie do AXIOM, rejestracja jest tylko formalnością, a [link do pobrania](https://drive.google.com/file/d/1JPCIZxeSMNA5G8WbT0i711aYzc-G5SKJ/view?usp=sharing) przychodzi w mailu od razu po wypełnieniu formularza.

#### FTK Forensic Toolkit

Jeśli kojarzysz bardzo popularny, darmowy program FTK Imager - to jest właśnie [pełny pakiet](https://www.exterro.com/forensic-toolkit) tej samej firmy do analizy śledczej, a nie tylko samo narzędzie do obrazowania dysków. Co ciekawe, wersję próbną można sobie [tak po prostu pobrać](https://accessdata.com/product-download/forensic-toolkit-ftk-version-7.1.0), bez wcześniejszej weryfikacji przez producenta, czy nawet próby rejestracji.

#### Autopsy

Powyższe 3 pakiety są narzędziami komercyjnymi (i to bardzo drogimi), posiadającymi autorskie rozwiązania do pracy z dowodami cyfrowymi - a więc operujemy w nich nie tylko na poziomie np. pojedynczych SMS-ów, zdjęć czy czegokolwiek innego, ale:
- różne typy danych można łączyć w grupy (te same również, np. ułożony ciąg SMS-ów może być jednym dowodem)
- dowody można łączyć w ramach "dochodzeń"
- dane te można importować i eksportować, [dzielić się pracą analityczną](https://forensictools.pl/wspoldzielenie-czynnosci-analitycznych-z-wykorzystaniem-platformy-magnet-axiom/) itd. - co ma sens o tyle, że AXIOM jest standardem branżowym

[Autopsy](https://www.autopsy.com/download/) (często używane w pakiecie z [The Sleuth Kit](https://www.sleuthkit.org/) do analizy obrazów dysków) to prawdopodobnie jedyne narzędzie open source, które przynajmniej usiłuje iść w podobnym kierunku.

#### inne narzędzia open source

Pozostałe polecane narzędzia open source są tak naprawdę po prostu specjalizowanymi dystrybucjami Linuxa, opartymi na Debianie lub Ubuntu, z dołożonymi ogólnie znanymi narzędziami do analizy konkretnych rzeczy (np. [RegRipper](https://www.kali.org/tools/regripper/) do analizy plików rejestru Windows), lepiej lub gorzej "poklejonymi" za pomocą autorskich skryptów.

W przypadku tych dystrybucji, główny nacisk położony jest na analizę pozyskanych danych źródłowych za pomocą indywidualnych narzędzi (zamiast jednolitego interfejsu, typowego dla rozwiązań komercyjnych) - z tą różnicą, że każda z nich dostarcza kilkadziesiąt do kilkuset dodatkowych narzędzi, już sensownie skonfigurowanych i gotowych do pracy. Zaś coś takiego jak "praca na dowodach" czy "praca na śledztwach" albo w ogóle nie istnieje (bo pracuje się zawsze w kontekście "komputera" czy "dysku"), albo istnieje w szczątkowej formie (np. w SANS SIFT poprzez automatyczne tworzenie struktur katalogów z artefaktami).

- [SANS SIFT](https://www.sans.org/tools/sift-workstation/) - do pobrania gotowego obrazu maszyny w [formacie OVA](https://pliki.wiki/extension/ova) musisz się zarejestrować, natomiast bez rejestracji pobierzesz instalatory dla Ubuntu i WSL (Windows 10)
- [CAINE](https://www.caine-live.net/)
- [CSI Linux](https://csilinux.com/)
- [Parrot OS](https://www.parrotsec.org/)
- [Kali Linux](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Kali-Linux) - ten sam, na którego nakładką jest Funkcjonariusz

## 5. Nadzór i wykrywanie nadużyć

##### Pegasus

W przypadku Pegasusa i w zasadzie każdego systemu, który ma być dopuszczony jako oficjalne narzędzie dla służb:
- różne aktywności związane z bieżącą obsługą całego systemu podzielone są na role i przypisane do nich uprawnienia - np. operator podsłuchów nie ma możliwości wprowadzania zmian w konfiguracji systemu, a obsługa techniczna nie może podsłuchiwać ofiar
- przy wprowadzaniu zmian konfiguracyjnych, jak również zakładaniu podsłuchów, obowiązuje albo "zasada czworga oczu" (czyli jedna osoba wykonuje, a druga patrzy na ekran i weryfikuje jej działania), albo - tam gdzie to technicznie wykonalne - mechanizm wersjonowania i przeglądu zmian (tzw. code review)
- **operator podsłuchów jest tylko pionkiem, w pełni rozliczalnym ze swoich działań**

Wszystkie te zasady mają w założeniu zapobiegać nadużyciom - zarówno tym indywidualnym (np. operator podejrzewa żonę o niewierność i chciałby ją podsłuchiwać), jak i instytucjonalnym (np. podsłuchiwanie polityków czy dziennikarzy). W praktyce, **skoro w tym drugim przypadku ograniczenia i tak nie działają, to czy sprawiedliwe jest utrzymywanie ich w tym pierwszym?**

##### Funkcjonariusz

Funkcjonariusz oparty jest na zgoła odmiennych założeniach:
- aby [rozpocząć korzystanie z systemu](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Jak-zacz%C4%85%C4%87%3F), nie są potrzebne [jakiekolwiek zgody przełożonych](https://github.com/funkcjonariusz/projekt/wiki/Pytania#przecie%C5%BC-cba-kupi%C5%82o-pegasusa-wi%C4%99c-po-co-mi-funkcjonariusz)
- operator ma władzę absolutną (tzw. uprawnienia root) nad własnymi urządzeniami, oraz nad eksfiltrowanymi danymi
- wszystkie urządzenia należą prywatnie do operatora - a w przypadku [większych ataków](Planowanie-eksfiltracji-danych-z-wielkiej-firmy), do organizatora ataku
- na urządzeniach włączone jest logowanie zdarzeń technicznych, umożliwiających [diagnozę ewentualnych problemów technicznych](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Rozwiazywanie-problemow), ale nic ponad to
- partycje z danymi (przynajmniej w przypadku podstawowego Funkcjonariusza) są [szyfrowane](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Wydajnosc-LUKS), z możliwością użycia 8 niezależnych kluczy dostępowych
- w przypadku fizycznej utraty urządzenia, nie da się go odróżnić od zwykłego Kali Linuxa Live [bez znajomości hasła](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Procedura-awaryjna)

Oczywiście operator nadal może zostać rozliczony ze wszystkiego, co dzieje się [poza samymi urządzeniami](Na-co-uwazac-wchodzac-do-czyjegos-biura%3F) - w szczególności jeśli jego działania zostaną zarejestrowane przez [kamery](Kamery,-czujki-ruchu-i-centralny-monitoring). Dlatego też w każdym ataku powinno być jak najmniej improwizacji, a jak najwięcej [działań ściśle zaplanowanych i przećwiczonych](Planowanie-eksfiltracji-danych-z-wielkiej-firmy#ostrze%C5%BCenie).
