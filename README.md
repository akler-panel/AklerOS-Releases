# AklerOS 0.15.1

Wydanie testowe dla Ubuntu Server 26.04 x86_64. Repozytorium dystrybucyjne zawiera instrukcję i [podpisane wydania](https://github.com/akler-panel/AklerOS-Releases/releases). Instalator nadaje właścicielowi panelu szerokie uprawnienia. Zacznij od czystej maszyny testowej.


Paczka do pierwszej instalacji na Linux x86_64. System odniesienia to Ubuntu Server 26.04 z systemd, APT, Pythonem 3, iproute2 i dostępem do repozytoriów. Potrzebny jest FFmpeg z protokołem fd. Zaloguj się przez SSH na własne konto z sudo. Zarezerwuj stały prywatny adres IPv4 w routerze. Sprawdź wolne porty TCP 8443, 8444, 8445 i 8450.

## Instalacja z GitHub Releases

Potrzebujesz curl, OpenSSL i certyfikatów CA. Konto GitHub jest zbędne. Wykonaj jako zwykły użytkownik z sudo.

    (d=$(mktemp -d) && cd "$d" && curl -fsSL https://github.com/akler-panel/AklerOS-Releases/releases/download/v0.15.1/get.sh -o get.sh && echo "1b90b256f844e8d63dffde1c8f9a4d5951bdd65a971efe82e021326de4984825  get.sh" | sha256sum -c - && bash get.sh install v0.15.1)

Skrypt weryfikuje podpis przed rozpakowaniem. Polecenie `bash get.sh --check` pobiera i sprawdza paczkę bez instalacji. Do zmiany wersji instalacji z paczki użyj `bash ~/server-panel/get.sh --update`. Kopia poprzedniego programu nie jest kopią danych aplikacji.

## Instalacja z archiwum

Skopiuj archiwum i plik .sha256 do pustego katalogu. Pobierz sumę z zaufanego źródła. Sama suma obok pliku wykrywa uszkodzenia, ale nie potwierdza autora. W tym katalogu wykonaj

    sha256sum -c akleros-0.15.1-linux-amd64.tar.gz.sha256 &&
    tar -xzf akleros-0.15.1-linux-amd64.tar.gz &&
    cd akleros-0.15.1-linux-amd64 &&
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
- W AklerVM wybór dotyczy każdej maszyny osobno. TPM i rejestr ustawień zostają w systemie.
- Sam panel i jego konfiguracja należą do użytkownika instalacji, w ~/server-panel.

## Sklep

AklerGames i AklerDrive są wbudowane i czekają na włączenie w sklepie po nowej instalacji. Odinstalowanie wyłącza dostęp, zachowuje dane i nie zatrzymuje gier. Ponowna instalacja przywraca również udostępnienia. AklerVM wymaga /dev/kvm i pobiera zależności z APT. Do Windows potrzebujesz własnego ISO. Odinstalowanie usuwa usługę VM i zachowuje maszyny. AIHub Lite to czat dla administratora. Wymaga działającego na tym serwerze [Ollama](https://docs.ollama.com/api/chat) z własnym modelem. Rozmowa pozostaje w otwartej karcie. Wersja Lite nie obejmuje klientów mobilnych i desktopowych, synchronizacji ani modułu zdalnego. Paczka nie zawiera kont, baz danych, serwerów gier, zewnętrznych aplikacji ani tunelu. Bazę MariaDB i środowisko Java skonfiguruj zgodnie z wymaganiami gry.

Sklep działa bez domeny wydawcy. Moduły dostarcza wydanie AklerOS. Paczka nie zawiera historii Git. Sklep pobiera podpisane interfejsy aplikacji i w razie problemu używa dołączonej wersji. Nowsze interfejsy można zainstalować w Ustawieniach. Usługi aktualizują się wraz z panelem. Panel sprawdza wydania po zalogowaniu i co sześć godzin.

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
