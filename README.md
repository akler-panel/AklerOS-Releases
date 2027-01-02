# AklerOS 0.15.11

Paczka do pierwszej instalacji na Linux x86_64. System odniesienia to Ubuntu Server 26.04 z systemd, APT, Pythonem 3, iproute2 i dostępem do repozytoriów. Potrzebny jest FFmpeg z protokołem fd. Zaloguj się przez SSH na własne konto z sudo. Na potrzeby automatycznej instalacji karta LAN powinna mieć jeden prywatny adres IPv4. Przy każdym starcie panel sprawdza adres tej samej karty. Po zmianie adresu odnawia lokalny certyfikat, więc ponownie sprawdź jego odcisk. Gdy podasz własny adres i podsieć, instalator pozostawi je stałe. Wymagane są porty TCP 8443 na adresie LAN i 8450 na 127.0.0.1. Jeśli domyślny port aplikacji jest zajęty, wybierz inny w jej ustawieniach.

Do pełnej obsługi serwera instalator wymaga sudo. Usługi zarządzające plikami systemowymi, Dockerem i maszynami wykonują operacje jako root. Strona i terminal działają z uprawnieniami konta instalatora. Chroń dostęp do tego konta i panelu jak dostęp do roota.

## Instalacja z GitHub Releases

Potrzebujesz curl, OpenSSL i certyfikatów CA. Konto GitHub jest zbędne. Wykonaj jako zwykły użytkownik z sudo.

    (d=$(mktemp -d) && cd "$d" && curl -fsSL https://github.com/akler-panel/AklerOS-Releases/releases/download/v0.15.11/get.sh -o get.sh && echo "9ad9a66c32784612c7c6543ee53d58136b7a674f112a8693af1d1d010c56a163  get.sh" | sha256sum -c - && bash get.sh install v0.15.11)

Skrypt weryfikuje podpis przed rozpakowaniem. Polecenie `bash get.sh --check` pobiera i sprawdza paczkę bez instalacji. Do zmiany wersji instalacji z paczki użyj `bash ~/server-panel/get.sh --update`. Kopia poprzedniego programu nie jest kopią danych aplikacji.

## Instalacja z archiwum

Skopiuj archiwum i plik .sha256 do pustego katalogu. Pobierz sumę z zaufanego źródła. Sama suma obok pliku wykrywa uszkodzenia, ale nie potwierdza autora. W tym katalogu wykonaj

    sha256sum -c akleros-0.15.11-linux-amd64.tar.gz.sha256 &&
    tar -xzf akleros-0.15.11-linux-amd64.tar.gz &&
    cd akleros-0.15.11-linux-amd64 &&
    bash setup.sh --check

Po udanej kontroli uruchom z tego samego katalogu

    bash setup.sh

Przy wielu kartach sieciowych możesz podać oba parametry, np. `bash setup.sh 192.168.1.100 192.168.1.0/24`. Sprawdź proponowany adres przed wpisaniem TAK. Instalator instaluje pakiety, w tym Docker, jeśli go brakuje. Dodaje usługi systemowe, regułę polkit i autostart panelu w ~/server-panel. Konto panelu ma dostęp do uprzywilejowanych operacji na całym systemie. Przed instalacją wykonaj kopię serwera. Instalator nie nadpisuje istniejącej instalacji i nie cofa automatycznie zmian w APT.

Po instalacji odczytaj prywatnie jednorazowy kod

    cat ~/server-panel/.local/password

Otwórz podany adres HTTPS na porcie 8443. Porównaj odcisk certyfikatu z wynikiem instalatora. Wpisz kod i ustaw własny login oraz unikalne, długie hasło. Certyfikat jest ważny rok. Zaplanuj odnowienie. Konta administratorów aplikacji ustawisz w Aplikacjach.

## Miejsce zapisu

Na jednym dysku wystarczy zaakceptować domyślne ścieżki. Przy wielu dyskach instalator proponuje zapisywalne, lokalne systemy plików ext3, ext4, XFS i Btrfs na urządzeniach blokowych z UUID. Nie partycjonuje, nie formatuje ani nie edytuje fstab. Zamontuj woluminy trwale przed instalacją. Katalog montowania i jego rodzice muszą należeć do roota i nie mogą być dostępne do zapisu dla grupy lub pozostałych użytkowników. Katalogi systemowe, prywatne katalogi domowe, ścieżki ze znakami sterującymi i niektórymi znakami specjalnymi są pomijane.

Wpisz numery po spacji lub naciśnij Enter, żeby pominąć dodatkowe dyski. Pierwszy wybór odpowiada za Import i udostępnienia zewnętrzne. Program zakłada katalog Import i prywatny .akler-vault na wybranych woluminach. Ścieżki i UUID są w /etc/akleros/volumes.json. Możesz dołączyć wolumin później przez `bash ~/server-panel/volume.sh --configure`. Przed odłączeniem woluminu zatrzymaj korzystające z niego usługi.

- AklerGames wybiera miejsce dla serwerów podczas pierwszej instalacji hosta. Katalog /srv/aklergames może wskazywać na .akler-games na wybranym woluminie. Istniejące światy nie są przenoszone.
- AklerDrive wybiera miejsce na dane kont przy aktywacji w sklepie i w administracji aplikacji. Zmiana dysku pozostawia poprzednią kopię.
- W AklerVM wybór dotyczy każdej maszyny osobno. W nowych maszynach stan TPM jest przechowywany obok dysku wirtualnego. Rejestr ustawień zostaje w systemie.
- Sam panel i jego konfiguracja należą do użytkownika instalacji, w ~/server-panel.

## Sklep

AklerGames i AklerDrive są wbudowane i czekają na włączenie w sklepie po nowej instalacji. Odinstalowanie wyłącza dostęp, zachowuje dane i nie zatrzymuje gier. Ponowna instalacja przywraca również udostępnienia. AklerVM wymaga /dev/kvm i pobiera zależności z APT. Do Windows potrzebujesz własnego ISO. Odinstalowanie usuwa usługę VM i zachowuje maszyny. Paczka nie zawiera kont, baz danych, serwerów gier, zewnętrznych aplikacji ani tunelu. Bazę MariaDB i środowisko Java skonfiguruj zgodnie z wymaganiami gry.

Sklep działa bez domeny wydawcy. Moduły dostarcza wydanie AklerOS. Paczka nie zawiera historii Git. Sklep pobiera podpisane interfejsy aplikacji i w razie problemu używa dołączonej wersji. Nowsze interfejsy można zainstalować w Ustawieniach. Usługi aktualizują się wraz z panelem. Panel sprawdza wydania po zalogowaniu i co sześć godzin.

## AIHub

Wybierz AIHub w Sklepie. Na Ubuntu Server 26.04 wymagany jest systemowy Python 3.14. Aplikacja pobiera zależności APT i Codex CLI z rejestru npm. Instalacja może potrwać kilka minut. Instalator sprawdza pakiet AIHub względem podpisanego wydania panelu, a Codex CLI względem przypiętej sumy SHA-512.

1. Otwórz AIHub z Aplikacji na porcie 8054. Pierwszy login to `owner`. Odczytaj hasło prywatnie przez SSH poleceniem `sudo cat /var/lib/akler-aihub/first-login`.
2. Zmień hasło w AIHub. Plik startowy zostanie usunięty. Dodaj własne źródło modeli lub zaloguj się do Codexa. Dostęp do usług i koszty zależą od Twojego konta.
3. Dane i klucz szyfrowania znajdują się w /var/lib/akler-aihub. Do kopii zatrzymaj usługę akler-aihub.service i zachowaj cały katalog wraz z uprawnieniami. Odinstalowanie zatrzymuje usługę i zachowuje dane.

Wydanie obejmuje aplikację serwerową i interfejs WWW. Tryb Codex obsługuje czat. Usługa WWW działa na oddzielnym koncie. Zatwierdzane zadania administracyjne obsługuje odrębna usługa z uprawnieniami root. W wersji publicznej zakres operacji zależy od konfiguracji i dostępnych narzędzi. Instalatory klientów desktopowych, Android i Wear OS są osobnymi projektami. AIHub aktualizuje się wraz z AklerOS. Po aktualizacji z AIHub Lite wybierz instalację AIHub w Sklepie.

## Opcjonalny pełny dostęp AIHub do serwera

W AklerOS otwórz **Aplikacje → AIHub → Ustawienia → Dostęp administracyjny AIHub**. Zobaczysz stan dostępu oraz instrukcję z poleceniami do skopiowania. Kopiowanie niczego nie uruchamia. Starsze instalacje mogą nie raportować stanu. W instalacjach zewnętrznych sprawdź dostępność narzędzia przed użyciem poleceń sklepowych.

Domyślnie AIHub używa ograniczonego zestawu narzędzi. Aktualizacja zachowuje tę zasadę. Pełny dostęp pozwala modelowi wykonywać dowolne polecenia jako root. Jedna zgoda obejmuje wiele poleceń przez maksymalnie 15 minut. AI może odczytać sekrety, usunąć dane i wprowadzić zmiany, które przetrwają wygaśnięcie zgody. Sprawdź historię rozmowy, załączniki i źródło modelu. Zatrzymanie pracy nie cofa zmian.

1. Zainstaluj AIHub ze sklepu lub zaktualizuj AklerOS. Zaloguj się jako właściciel. W AIHub wybierz Ustawienia → Bezpieczeństwo i ustaw osobne hasło administracyjne.
2. Poczekaj na koniec aktywnych zadań. Na serwerze głównym w terminalu wykonaj `sudo akler-ai-admin enable`. Przeczytaj ostrzeżenie i potwierdź własnym hasłem administracyjnym AIHub. Polecenie restartuje AIHub.
3. Odśwież AIHub. W prywatnej rozmowie z własnym źródłem Codex wybierz tryb administracyjny. Przed wysłaniem sprawdź nazwę serwera i zakres zgody. Hasło wpisuj tylko w formularzu. Zwykłe rozmowy i inni użytkownicy nie dostają powłoki.
4. Dla drugiego serwera wykonaj parowanie opisane poniżej i zaznacz zgodę na zadania administracyjne w ustawieniach modułu. Na serwerze głównym odczytaj klucz publiczny przez `sudo akler-ai-admin key`. Na module uruchom `sudo akler-ai-admin trust`, sprawdź wyświetlony adres i wklej klucz uzyskany bezpośrednio od administratora panelu. Ten krok upoważnia właściciela panelu do zatwierdzania poleceń root na module. Nie trzeba otwierać portu na module.
5. Stan sprawdzisz przez `sudo akler-ai-admin status`. Na module `sudo akler-ai-admin untrust` cofa zaufanie. Na każdym serwerze `sudo akler-ai-admin disable` usuwa lokalną konfigurację pełnego dostępu i klucze zadań. Po zmianie klucza lub ponownym parowaniu powtórz krok 4. Zmiany restartują AIHub. Nie usuwają rozmów.

## Logowanie z telefonu i komputera

Podaj domenę HTTPS głównego AIHub, bez ścieżki, oraz login i hasło do AIHub. Hasło administracyjne służy do zatwierdzania zadań. Gdy stara aplikacja Android nie ma pola domeny lub zgłasza błąd dostępu do źródła przy logowaniu, zaloguj się w przeglądarce do AIHub i wybierz **Ustawienia → Aplikacje → Android → Pobierz APK**, jeśli administrator udostępnił paczki klientów. Zaktualizuj aplikację bez usuwania poprzedniej. Wybierz wersję 0.8.1 lub nowszą na telefon i Wear OS. Dla komputerów z obsługą zadań lokalnych użyj wersji 0.9.2 lub nowszej.

## Dwa serwery z AIHub

1. Na obu komputerach zainstaluj AklerOS i AIHub ze sklepu. Dyski i konta możesz wybrać osobno na każdym serwerze.
2. Na pierwszym serwerze pozostaw „Panel główny”. W ustawieniach AIHub otwórz „Dodaj domenę” lub użyj już skonfigurowanego adresu HTTPS. Sprawdź dostęp z drugiej lokalizacji. Certyfikat musi być zaufany, a pośrednik musi przepuszczać żądania aplikacji do /api/node-poll.
3. Na pierwszym serwerze w AIHub wybierz Ustawienia → Urządzenia. Nazwij drugi serwer i wygeneruj jednorazowy kod. Na drugim w AklerOS wybierz Aplikacje → AIHub → Ustawienia → Moduł, podaj adres głównego AIHub i kod w ciągu 10 minut. Zatwierdź hasłem drugiego AklerOS.
4. Sprawdź status połączenia. Moduł sam nawiązuje połączenie wychodzące. Nie wymaga wystawienia własnego portu, dodatkowej domeny ani stałego IP. Po przełączeniu na „Panel główny” serwer ponownie udostępnia własny interfejs i przestaje łączyć się jako moduł. Przed zmianą roli zaktualizuj oba urządzenia i zaczekaj na zapis odpowiedzi.
5. Oddzielnie zarządzane instalacje AIHub mogą użyć znacznika /etc/akler-aihub/external, aby aktualizacja AklerOS pozostawiła ich usługi i kod bez zmian. W takim przypadku aktualizacje AIHub są obowiązkiem administratora.

### Rozmowy na module

Panel główny obsługuje konta modeli i limity. Pobiera kontekst i załączniki potrzebne do wykonania zadania, a po zapisaniu odpowiedzi na module usuwa kopię roboczą. Po odłączeniu modułu jego rozmowy znikają z listy panelu. Dotychczasowy tryb „Panel i moduł” nie zmienia się automatycznie. Przy następnej zmianie ustawień wybierz jedną rolę.

W otwartej rozmowie kliknij tytuł lub wybierz ⋯ obok nazwy na liście „Wszystko”. W polu „Dostęp do serwera” wybierz „Administracja serwerem” i zapisz. Opcja dotyczy istniejących i nowych prywatnych rozmów właściciela. Najpierw usuń ewentualnych uczestników w zakładce „Udostępnianie”. Dla rozmów przechowywanych na module miejscem wykonania zadań administracyjnych jest ten moduł. Każde zadanie wymaga zatwierdzenia. Utrata połączenia lub zaufania nie powoduje przełączenia zadania na panel główny.

## Przed pozostawieniem serwera bez dostępu lokalnego

- Ogranicz zarządzanie do zaufanej sieci lub VPN. Nie przekierowuj portów administracyjnych do internetu. Chroń konto systemowe jak konto root.
- Utrzymaj niezależny dostęp SSH przez VPN i sprawdź logowanie z innej sieci. Sprawdź działanie po restarcie, zanim wywieziesz sprzęt.
- Wykonaj zaszyfrowaną kopię danych i konfiguracji poza hostem. Przetestuj przywrócenie. Uwzględnij katalog .local, dane usług, bazy i stan TPM maszyn.
- Przy problemie sprawdź usługi i dziennik przez SSH.

    systemctl --user status akleros
    journalctl --user -u akleros -n 50
    systemctl status akler-engine.socket akler-files.socket
    systemctl --user restart akleros

Restart panelu kończy sesje. Przed udostępnieniem dzienników usuń dane prywatne.

## Odzyskanie dostępu do panelu

Po skonfigurowaniu konta zaloguj się przez SSH jako użytkownik instalacji i uruchom `bash ~/server-panel/konto.sh` bez sudo. Możesz zmienić sam login, samo hasło albo oba. Restart zakończy sesje w panelu.

## Zmiany w 0.15.3

- W Plikach widać również zamontowane dyski spoza magazynów aplikacji. System i AppData otwierają się w trybie administratora po potwierdzeniu hasła na 30 minut. Panel respektuje montowanie tylko do odczytu.
- Docker grupuje kontenery według projektu Compose. Rozwiń kafelek, aby przejrzeć poszczególne usługi, ich obciążenie i logi.
- W Sieci i Przekierowaniach widać trasy pobrane z API Cloudflare. Trasy utworzone poza panelem edytujesz w Cloudflare. Porty wyłączonych kontenerów mają oznaczenie „nieaktywny”.
- Ustawienia aplikacji otwierają osobny widok. AIHub korzysta z własnej strony ustawień.

## Zmiany w 0.15.4

- Docker automatycznie rozpoznaje projekty Compose i oferuje wspólny start, zatrzymanie oraz restart aktywnych usług. Grupa z działającymi usługami jest zielona. Operacje obejmują istniejące kontenery usług projektu, pomijają jednorazowe zadania Compose.
- Instalator sprawdza połączenie z usługami plików i Dockera. W Plikach widać też informację o wykrytych niezamontowanych woluminach. Instalator nie montuje ani nie formatuje ich samodzielnie.

## Zmiany w 0.15.5

AklerGames obsługuje zarejestrowane przez administratora instancje Garry’s Mod dla Linux SRCDS. W konfiguracji można zmienić mapę, tryb, port, liczbę miejsc i kolekcję Workshop oraz otworzyć server.cfg. Pakiet zawiera szablon usługi. Administrator osobno zapewnia pliki serwera, biblioteki 32-bitowe i dane do logowania Steam. Instalacja panelu nie uruchamia serwera GMod.

## Zmiany w 0.15.6

Poprawiono kompletność paczki instalacyjnej dla GMod oraz dodano sprawdzanie skryptów i szablonu usługi przed publikacją. Użyj tego wydania zamiast 0.15.5.

## Zmiany w 0.15.7

- W terminalu można zamknąć dowolną z maksymalnie 12 kart.
- Rozwinięte grupy Docker Compose zachowują stan. W przekierowaniach ołówek zmienia nazwę, a puste pole przywraca nazwę automatyczną.
- „Usuń” po potwierdzeniu trwale usuwa pliki i foldery. Dotychczasowy katalog .Kosz pozostaje na dysku.
- W plikach użyj menu lub zaznacz jeden element i wybierz „Udostępnij w AklerDisk”. Obsługiwane są Dane SSD, foldery aplikacji i gier oraz wybrany wolumin.
- W AklerVM poprawiono wybór dodatkowego dysku. Aby dodać zamontowany dysk po instalacji, uruchom `bash ~/server-panel/volume.sh --configure`.
- W ustawieniach są dostępne aktualizacje panelu i aplikacji. AIHub rozdziela wybór serwera od historii rozmów na komputerach.

## Zmiany w 0.15.11

- AklerVM: osobny port, profile ustawień pulpitu, dźwięk VNC, opcjonalne wideo VP8, stałe logowanie i linki tymczasowe.
- AklerDrive: zarządzanie publikacjami, uprawnieniami i limitami.
- Pulpit: pobór mocy, automatyczne skróty, postęp operacji.
- Pliki: wybór katalogu docelowego i dodatkowe formaty archiwów.

## Zmiany w 0.15.10

- Ustawienia AIHub pokazują stan dostępu administracyjnego oraz instrukcję aktywacji i cofnięcia zgody.
- Ustawienia administracji w prywatnych rozmowach na zaufanych modułach i obsługa kont Codex oraz API z panelu głównego.
- Menu ⋯ w historii „Wszystko” otwiera ustawienia wybranej rozmowy również po zmianie serwera.
- Aktualizacja zachowuje dotychczasowe uprawnienia. Włączenie pełnego dostępu wciąż wymaga zgody administratora serwera.

## Zmiany w 0.15.9

- AIHub pozwala właścicielowi włączyć zadania root na serwerze głównym i zaufanych modułach.
- Potwierdzanie zadania nie zawiera już pola wersji GitHub.

## Zmiany w 0.15.8

- AklerVM wysyła żądanie zamknięcia systemu. Po 45 sekundach wymusza zatrzymanie, jeśli nadal działa ta sama sesja. Wymuszenie może spowodować utratę niezapisanych danych.
- AklerGames odróżnia gry ikonami. Aby zobaczyć serwery na danym hoście, utwórz administratora w Aplikacje → AklerGames → Ustawienia na tym hoście i zaloguj się w AklerGames.
- Pulpit pokazuje bieżące instalacje, aktualizacje i transfery. Pasek bez procentów oznacza, że rozmiar pobierania lub czas trwania pozostają nieznane.
- Ustawienia pokazują wykryte domeny aplikacji oraz stan połączeń AIHub.

## Statystyki instalacji
Po pierwszym otwarciu pulpitu po zalogowaniu AklerOS automatycznie zgłasza instalację do stats.cfelmc.pl, także po aktualizacji ze starszej wersji bez licznika. Wysyła tylko losowy kod jednorazowy. Po błędzie ponawia próbę co 6 godzin. Odbiornik zachowuje sumę oraz przez 7 dni skrót kodu do usuwania duplikatów. Cloudflare widzi IP połączenia. Baza nie zapisuje IP.

### Dobrowolne raporty aktywności
W Ustawieniach w sekcji Aktualizacje można dobrowolnie włączyć raportowanie.
Domyślnie jest wyłączone. Raport zawiera losowy identyfikator instalacji,
wersję panelu i nazwy zainstalowanych dodatków z katalogu. Połączenie HTTPS
ujawnia IP odbiorcy i operatorowi jego sieci. Baza nie zapisuje IP.
Zapisuje skrót identyfikatora oraz dzień i zawartość ostatniego raportu.
Usuwa wpis po 90 dniach nieaktywności. Wyłączenie zatrzymuje raportowanie
i usuwa identyfikator z serwera użytkownika. Po ponownym włączeniu powstaje
nowy identyfikator. Wyniki są przybliżone i zależą od zgód użytkowników.
