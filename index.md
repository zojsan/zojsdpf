# Polityka prywatności aplikacji ZojsDPF

Ostatnia aktualizacja: 26 grudnia 2026

ZojsDPF to darmowa aplikacja do odczytu stanu filtra cząstek stałych (DPF) w samochodzie przez adapter
OBD (ELM327) podłączany przez Bluetooth albo Wi-Fi. Aplikacja tylko odczytuje dane z samochodu i nie zmienia ustawień
sterowników. Jedyny wyjątek to skasowanie zapisanych błędów, i to wyłącznie na wyraźne polecenie użytkownika.

## Jakie dane przetwarza aplikacja
- **Dane z samochodu** odczytane przez adapter OBD: temperatury, ilość sadzy, przebieg, stan wypalania,
  kody błędów i numer VIN. Numer VIN służy tylko do zapamiętania ustawień osobno dla każdego auta.
- **Logi pracy** (zapis komunikacji z adapterem) zapisywane w pamięci telefonu.
- **Nagrania dźwięku**: tylko gdy użytkownik sam nagra własny dźwięk powiadomienia w ustawieniach.
  Nagranie zostaje w telefonie.

## Gdzie trafiają dane
Dane zostają **w telefonie**. Aplikacja nie ma kont użytkowników, reklam, statystyk ani analityki
i nie przekazuje danych firmom trzecim.

**Wersja testowa – „Pomóż dodać moje auto”.** Tylko po zgodzie użytkownika na tę funkcję aplikacja po
zamknięciu pyta, czy wysłać logi autorowi. Po stuknięciu „Wyślij” paczka logów (z usuniętym numerem VIN
i nazwą Bluetooth samochodu) jest przesyłana przez internet szyfrowanym połączeniem do skryptu Google Apps
Script autora, który przekazuje ją e-mailem na adres autora. Bez stuknięcia „Wyślij” nic nie jest wysyłane.
Zgodę można w każdej chwili wycofać w Ustawieniach („Zakończ pomoc”). Logi służą tylko do rozwijania
aplikacji i dodawania obsługi kolejnych samochodów; na prośbę użytkownika autor je usuwa.

Użytkownik może **sam** wysłać plik logu, np. e-mailem do autora, gdy potrzebuje pomocy. Robi to przez
systemowe okno „Udostępnij” i sam wybiera program oraz odbiorcę. Przed wysłaniem pomocy aplikacja usuwa
z logów numer VIN. Przesłane logi służą tylko do znalezienia i poprawienia błędów aplikacji.

## Uprawnienia
- **Bluetooth**: połączenie ze sparowanym adapterem OBD i rozpoznanie połączenia z samochodem.
- **Internet i stan sieci**: połączenie z adapterem OBD przez Wi-Fi oraz – w wersji testowej, po stuknięciu
  „Wyślij” – przesłanie logów autorowi.
- **Powiadomienia i praca w tle**: pokazywanie stanu DPF podczas jazdy.
- **Mikrofon**: tylko do nagrania własnego dźwięku na żądanie użytkownika.
- **Wyświetlanie nad innymi aplikacjami**: opcjonalny pływający wskaźnik stanu DPF.

## Usuwanie danych
Odinstalowanie aplikacji albo wyczyszczenie jej danych w ustawieniach telefonu usuwa wszystkie
zapisane dane.

## Kontakt
Pytania dotyczące prywatności: zojsan@gmail.com
