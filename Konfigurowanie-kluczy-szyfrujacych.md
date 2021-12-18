# Chciałbym zaatakować firmę X, która ma ok. 5000 komputerów z zaszyfrowanymi dyskami. Namierzyłem już osobę, którą mogę zmusić do wydania kluczy, ale co dalej?

## Kwestie prawne

Dla pewności: czy masz tytuł prawny do używania Funkcjonariusza? Zerknij na [tą stronę](https://github.com/funkcjonariusz/projekt/wiki/Kwestie-prawne), **zanim** przejdziesz dalej.

## Niezbędny sprzęt

Eksfiltracja danych z 5000 komputerów jest wyzwaniem. Aby podejść do tego wyzwania z sensem, potrzebujesz nie tylko szczegółowego planu działania, ale również odpowiedniej ilości sprzętu. Na [tej stronie](Planowanie-eksfiltracji-danych-z-wielkiej-firmy) znajdziesz szczegółową instrukcję, dzięki której wyliczysz ilość potrzebnych nośników na eksfiltrowane dane (z kolei [tutaj](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Polecany-sprzet) znajdziesz nasze rekomendacje co do wyboru modeli dysków SSD najbardziej właściwych w danej sytuacji).

## Szyfrowanie dysków - wstęp

Szyfrowanie dysków twardych staje się z roku na rok coraz bardziej popularne. Szczególnie od roku 2018, gdy zaczęło obowiązywać RODO, szyfrowanie dysków w większych firmach stało się de facto standardem dla laptopów i innych urządzeń mobilnych, zabezpieczanych w ten sposób na wypadek kradzieży urządzenia.

Funkcjonariusz wspiera [4 najbardziej istotne metody szyfrowania](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow). Oczywiście samo "wsparcie" nie wystarczy - aby możliwa była eksfiltracja danych z zaszyfrowanego dysku, potrzebujesz kluczy szyfrujących (najczęściej w postaci hasła, lub tzw. klucza odzyskiwania). Funkcjonariusz zapewnia pełną automatyzację obsługi takich kluczy (np. automatyczne wyszukanie klucza pasującego do danego dysku), ale **Twoją rolą jest dostarczenie kluczy**.

## Jak firmy przechowują klucze szyfrujące i jak je pozyskać?

W firmach operujących setkami lub tysiącami komputerów, standardem jest zarządzanie użytkownikami i samymi komputerami za pomocą Microsoft [Active Directory](https://pasja-informatyki.pl/sieci-komputerowe/active-directory-wstep/) (czyli za pomocą tzw. domeny), bardzo często obudowanego narzędziami wspomagającymi zarządzanie grupowe typu [ManageEngine](https://www.manageengine.com/pl/service-desk/), wzmacniającymi bezpieczeństwo typu CyberArk, i innymi.

Środowisko Active Directory jest najbardziej oczywistym miejscem składowania kluczy odzyskiwania do dysków zaszyfrowanych Bitlockerem (klucze te są standardowo replikowane do [AD DS](https://docs.microsoft.com/en-us/windows/security/information-protection/bitlocker/prepare-your-organization-for-bitlocker-planning-and-policies) podczas instalacji nowych komputerów). Klucze te można potem znaleźć w pliku `ntds.dit`, który znajduje się na każdym tzw. kontrolerze domeny (DC, Domain Controller) - a serwery z tą rolą, z uwagi na swoją krytyczność najczęściej nie mają zaszyfrowanych dysków.

Plik `ntds.dit` jest główną bazą danych całego środowiska AD i jako taki, jest [chroniony przed bezpośrednim dostępem](https://programmerall.com/article/97622231488/), a w konsekwencji kradzieżą. Nie oznaczy to jednak, że nie da się [dostać do jego zawartości](https://stealthbits.com/blog/extracting-password-hashes-from-the-ntds-dit-file/). Można np. odzyskać jego kopię z Volume Shadow Copy, albo wykonać jego zrzut poleceniem `ntdsutil`. A mając już kopię tego pliku, można wyciągnąć z niego hasła FVE Bitlockera [tym skryptem](https://github.com/gtworek/PSBits/blob/master/Misc/ExtractFVEPasswordsFromNTDS.ps1).

Czasami zamiast Active Directory, używane są inne systemy tzw. usług katalogowych. Jednak niezależnie od używanego w danej firmie systemu, możesz się spodziewać, że proces zarządzania kluczami szyfrującymi jest w pełni zautomatyzowany. A zatem:

- kluczy tych nie znajdziesz na papierze ani w Excelu
- są zaszyte w jakiejś bazie danych i niemal na pewno dostęp do nich jest logowany
- dostęp do nich ma bardzo ograniczona grupa pracowników

Zespoły mające dostęp do takich baz mogą się różnie nazywać, w zależności od organizacji całego IT w firmie - np. w firmach opartych na [ITIL](https://blog.conlea.pl/czym-jest-itil-wszystko-o-zarzadzaniu-uslugami-it) będzie to [ServiceDesk](https://blog.conlea.pl/service-desk-w-itil), gdzie indziej może to być Helpdesk, IT Support, Centrum Usług Wspólnych (Shared Services Center).

Powyższe ograniczenia sprawiają, że nawet jeśli zdołasz znaleźć pracownika z dostępem do takiej bazy i odpowiednio go "zmotywować", to sam proces zdobywania takiej bazy będzie najczęściej albo długotrwały (jeśli ma pozostać niezauważony), albo mocno ryzykowny. Przygotowując atak na dużą firmę, powinieneś wziąć to pod uwagę jako jedno z zagrożeń dla całego planu.

## Jak rozpoznać typ klucza szyfrującego?

Funkcjonariusz wspiera 4 metody szyfrowania - wygląd klucza w każdej z nich jest inny:

- [Bitlocker](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow-(Bitlocker)) - operuje na dwóch typach kluczy: haśle użytkownika (przy prawidłowo wdrożonym Bitlockerze, zna je tylko i wyłącznie użytkownik) oraz tzw. kluczu odzyskiwania, który jest przesyłany do AD i wygląda następująco: `123456-123456-123456-123456-123456-123456-123456-123456`
- [Apple FileVault](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow-(FileVault)) - podobnie jak Bitlocker, operuje na hasłach znanych tylko przez użytkownika oraz kluczach odzyskiwania, które wyglądają następująco: `ABCD-1234-5678-90AB-CDEF-1234`
- [VeraCrypt](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow-(VeraCrypt)) - tu kluczem może być hasło użytkownika, zawartość podanego pliku, lub jedno i drugie (Funkcjonariusz w tej chwili nie obsługuje tych plików) - hasło to nie jest nigdzie automatycznie przesyłane, a sam VeraCrypt jest stosowany raczej indywidualnie (gdzie użytkownik sam sobie szyfruje powierzony mu komputer), niż grupowo w firmach
- [LUKS](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow-(LUKS)) - kluczem jest hasło użytkownika lub zawartość podanego pliku (jedno lub drugie, z czego Funkcjonariusz obsługuje tylko hasła), przy czym LUKS posiada 8 osobnych slotów, do których można przypisać różne hasła lub pliki

Hasła tworzone samodzielnie przez użytkownika, w przeciwieństwie do kluczy odzyskiwania, mogą mieć całkowicie różną postać - natomiast na podstawie samej postaci można wyciągnąć ciekawe wnioski, np.:

- `August!2021` - tego typu hasła sugerują, że firma narzuca pracownikom częste zmiany haseł
- `WAW.1817` - tego typu hasła sugerują trzy rzeczy:
    - hasło nie zostało wymyślone przez samego użytkownika, ale założone automatycznie (najczęściej podczas instalacji Windows na nowym komputerze)
    - poszczególne elementy tego hasła są prawdopodobnie związane z czynnikami naturalnymi (np. "WAW" może oznaczać komputer przydzielony pracownikowi w Warszawie, a "1817" jest prawdopodobnie albo numerem seryjnym komputera przydzielanym przez firmę podczas instalacji, albo numerem ewidencyjnym środka trwałego, albo wręcz fragmentem jakiegoś numeru seryjnego, który można znaleźć na obudowie komputera)
    - w związku z tym, przewidzenie prawidłowego hasła dla danego komputera jest potencjalnie łatwe - tym łatwiejsze, im więcej wiedzy udało się nam zebrać o firmie, stosowanych w niej praktykach, sprzęcie komputerowym itp.
- `MyVCBootPassword123`
- `R3c0ve4y_p@sSw0rd`
- `mStVIozEkbCTq1KYqElbkkd3TKQGpRak` - długie i całkowicie losowe ciągi znaków sugerują dwie rzeczy:
   - pracownik najprawdopodobniej używa menedżera haseł (indywidualnego lub grupowego)
   - najprawdopodobniej nie jest to hasło do dysku (gdyż podczas uruchamiania komputera menedżer haseł nie jest jeszcze dostępny, a hasło w takiej postaci jest bardzo trudne i czasochłonne do wpisania ręcznie - ewentualnie może to być hasło do dysku maszyny wirtualnej, uruchamianej z poziomu Windows)

## Jak ustalić realną wartość kupowanych haseł?

Zanim odkupisz od pracownika (czy kogokolwiek innego) bazę kluczy odzyskiwania lub haseł, zweryfikuj 3 aspekty:

1. **Czy te hasła/klucze pasują do którejś z [metod szyfrowania](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow#wspierane-typy-partycji-i-systemy-plik%C3%B3w) obsługiwanych przez Funkcjonariusza?** Jeśli nie, będą bezużyteczne, albo w najlepszym wypadku ich obsługę trzeba będzie samodzielnie zaimplementować.

2. **Jak te hasła/klucze wyglądają?** I czy są to same hasła, czy też są powiązane z innymi danymi? A jeśli tak, jakimi? Przede wszystkim:
- czy wyglądają jak klucze odzyskiwania Bitlockera lub Apple FileVault?
- czy wyglądają jak hasła tworzone przez samych użytkowników? jeśli tak, to czy dostrzegasz w nich jakieś schematy?
- czy wyglądają jako kody PIN? (np. `1234`, `123456`)
- czy są do nich jakoś przypisane jakieś nazwy plików, numery seryjne czegokolwiek, albo jakieś inne dane? jeśli tak, to czy te dodatkowe dane zawierają coś, co wygląda na numer seryjny dysku twardego?

Pamiętaj że numery seryjne dysków twardych różnych producentów mają bardzo różną formę, np.:

- `WD-WXB1HB4WRMM5` (Western Digital, dyski konsumenckie i USB)
- `3WGMWHCJ` (Western Digital, dyski serwerowe i linia produktów HGST)
- `5NK0071W` (Seagate)
- `S1XWJ1KS928872` (Samsung)
- `4C530001311104105165` (SanDisk)
- `OCZ-481V7ELJU81890TW` (OCZ)
- `P02012409004` (Plextor)

W przypadku kluczy odzyskiwania do Bitlockera lub Apple FileVault jesteś w o tyle lepszej sytuacji, że:
- są one generowane raz i najczęściej nie są już nigdy zmieniane (w przeciwieństwie do haseł, które użytkownik może zmieniać w dowolnym momencie, a czasem nawet bywa do tego zmuszany) - a co za tym idzie, nie ma ryzyka, że kupowane dane są już zwyczajnie nieaktualne
- jest większa szansa, że są one generowane w ustandaryzowany, czy wręcz zautomatyzowany sposób, a następnie wiązane w jakimś systemie z konkretnym pracownikiem, [środkiem trwałym](https://poradnikprzedsiebiorcy.pl/-ewidencja-srodkow-trwalych), komputerem, czy dyskiem (w przeciwieństwie do VeraCrypta i LUKS, które częściej są zakładane samodzielnie przez użytkowników, w związku z czym najczęściej ciężko w ich przypadku o jakikolwiek spójny rejestr kluczy przypisanych do sprzętu)

Funkcjonariusz na chwilę obecną (grudzień 2021) nie obsługuje żadnych kluczy sprzętowych:
- modułów TPM
- kluczy U2F (Yubikey, Google Titan itd.)
- kart inteligentnych (smart card)
- urządzeń biometrycznych
- modułów HSM
- kluczy plikowych połączonych z hasłami (ich wsparcie jest planowane na 2022)

Natomiast kody PIN najczęściej służą do odblokowania właściwego klucza w [module TPM](https://support.microsoft.com/pl-pl/topic/co-to-jest-modu%C5%82-tpm-705f241d-025d-4470-80c5-4feeb24fa1ee) - więc Funkcjonariusz nie będzie w stanie ich wykorzystać.

3. **Z jakimi konkretnie danymi te hasła/klucze są powiązane?** Czy w praktyce jesteś w stanie odtworzyć powiązania z konkretnymi dyskami twardymi?

Możesz załadować na dysk z Funkcjonariuszem same hasła, bez jakichkolwiek dodatkowych danych - wtedy jednak dla każdego zaszyfrowanego dysku Funkcjonariusz będzie musiał po kolei sprawdzić wszystkie załadowane hasła (gdy już zdoła to hasło dopasować, przypisze je do dysku na przyszłość - ale musi to być robione dla każdego dysku i hasła osobno). Ma to sens, jeśli udało Ci się pozyskać np. 10 czy 30 haseł do kluczowych komputerów, ale już mając np. 1600 haseł do wypróbowania na 1600 zaszyfrowanych komputerach, będzie to kompletnie niepraktyczne czasowo.

## Co jeśli nie jesteś w stanie zdobyć haseł przypisanych do konkretnych dysków?

Jeśli nie jesteś w stanie pozyskać kluczy połączonych z konkretnymi dyskami twardymi, nadal możesz próbować **ograniczać ilość kluczy do przetestowania** na każdym z eksfiltrowanych komputerów, poprzez podział posiadanej listy kluczy na mniejsze kawałki w oparciu o takie informacje, jakie udało Ci się nt. tych kluczy zdobyć - np. w oparciu o:

- zawody/stanowiska pracy
- działy
- budynki (albo miasta)
- marki komputerów
- daty związane z poszczególnymi komputerami (zakupu, serwisowania, zaplanowanej wymiany itp.)
- cechy charakterystyczne związane z konkretnymi dostawcami (np. popularny sklep X-Kom.pl sprzedaje komputery w różnych wariantach, różniących się wielkością RAM i dysku twardego, do większych konfiguracji dokładając prawie zawsze RAM marki GoodRAM, oraz dyski SSD ADATA lub Patriot)
- standard komputera (np. firma wymienia i rotuje laptopy co 2 lata, gdzie pierwsze 2 lata komputer spędza w zarządzie, potem kolejne 2 lata u programistów, a kolejne w obsłudze klienta - jest to jak najbardziej realny przykład z dużej polskiej firmy)

Stosując tego typu techniki, zamiast np. 5240 kluczy Bitlocker do przetestowania na każdym komputerze, możesz mieć np.:

- 21 kluczy do komputerów VIP (zarządu, właścicieli, innych strategicznie ważnych osób)
- 48 kluczy do komputerów pracowników działu administracji we wszystkich siedzibach (i nawet jeśli trudno je będzie dalej dzielić, to w jednym budynku najprawdopodobniej będziesz eksfiltrował 1-2 takie komputery, więc dużo kluczy nie stanowi problemu)
- 24 klucze do komputerów pracowników "twardego" HR (tych od wynagrodzeń)
- 74 klucze do komputerów pracowników "miękkiego" HR - w tym 18 w głównym dziale i 56 "HR Business Partnerów" rozsianych po wszystkich budynkach i działach (a więc znowu po 1-2 komputery w jednym miejscu, więc skanowanie ponad 50 kluczy nie stanowi problemu)
- 173 klucze do komputerów programistów, w tym 96 zatrudnionych przed 2019 z laptopami poprzedniej generacji i 77 po 2019 (te liczby są już trochę zbyt duże do efektywnego czasowo ataku, ale mając więcej informacji możesz próbować dalej dzielić te listy coraz mniejsze kawałki)
- itd.

Generalnie, **im więcej wiesz o atakowanej firmie, tym krótsze listy haseł jesteś w stanie przygotować.**

## Porządkowanie i wgrywanie kluczy na dyski z Funkcjonariuszem

Gdy zebrałeś już całą potencjalnie przydatną wiedzę o firmie i wszedłeś w posiadanie listy haseł/kluczy, czas na konfigurację dysków z Funkcjonariuszem.

[Ten artykuł](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow#przechowywanie-kluczy) szczegółowo opisuje, w jaki sposób Funkcjonariusz przechowuje i obsługuje klucze:
- przypisane do konkretnego dysku twardego
- nieprzypisane

Jeśli masz jakieś klucze skojarzone z konkretnymi dyskami, możesz je skonfigurować za pomocą skryptu `save-drive-encryption-key.sh`, albo bezpośrednio wgrać pliki w odpowiednim formacie do [katalogu z kluczami](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow#miejsce-przechowywania-kluczy).

Natomiast w przypadku pozostałych (nieskojarzonych) kluczy:

1. Przyjrzyj się im i podziel je na klucze odzyskiwania do Bitlockera i Apple FileVault, oraz hasła LUKS, VeraCrypt i [inne wg tego opisu](#jak-rozpozna%C4%87-typ-klucza-szyfruj%C4%85cego). Poszczególne grupy kluczy zapisuj w osobnych plikach.

2. Przyjrzyj się przykładowym repozytoriom konfiguracyjnym. Następnie na ich podstawie stwórz dla poszczególnych grup kluczy [prywatne repozytoria](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Konfiguracja#instalacja-repozytorium-prywatnego) zawierające pliki:

- [`bitlocker.keys`](https://github.com/drivebadger/keys-bitlocker-demo)
- [`filevault.keys`](https://github.com/drivebadger/keys-filevault-demo)
- [`veracrypt.keys`](https://github.com/drivebadger/keys-veracrypt-demo)
- [`luks.keys`](https://github.com/drivebadger/keys-luks-demo)



Next, you should put these files into Git repositories:

- create as many private Git repositories as required (one file per repository, and follow the structure of demo repositories linked above)
- using `/opt/drivebadger/internal/git/key.sh` script create ssh keys named after created repositories
- register generated public keys as deployment keys for associated repositories
- look at the end of `/opt/drivebadger/internal/git/pull.sh` script, at first `git pull` command (with variables):
    - assemble the similar `git clone` commands for your repositories
    - clone them into `/opt/drivebadger/config` directory on all your Drive Badger devices

**Once done properly, you'll be able to pull all future changes just by executing `/opt/drivebadger/update.sh` script.** You can test it now by executing it and:

- if it asks you for password, or print something like "Permission denied", then you did something wrong with deployment key(s)
- it it just prints "Already up to date." for each repository, your Drive Badger device is ready

### Protections against untrustworthy attack operators

Choosing the right people for the attack operator role is beyond the scope of this page. However, the below advices can help you reduce impact of choosing the wrong person:

1. You can split your key lists into any number of individual repositories you want - for example you can split all Bitlocker keys into separate `bitlocker.keys` files for each building and floor. This way, attack operator assigned to floors 7 and 8 will receive Drive Badger devices with deployed only "his" keys, instead of all.

2. It is wise to register separate Git deployment keys for each Drive Badger device - this way you will be able to "disconnect" any device from future updates in case when it falls into the wrong hands.

3. Finally, you can totally skip the deployment using Git repositories and write your own process oF deploying particular keys to particular devices - just make sure to visit [this page](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Konfiguracja) to see, what configuration files do you need, and how they should be organized.
