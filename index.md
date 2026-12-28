# Polityka prywatności aplikacji ZojsDPF

Ostatnia aktualizacja: 28 grudnia 2026

ZojsDPF to darmowa aplikacja do odczytu stanu filtra cząstek stałych (DPF) w samochodzie przez adapter
OBD (ELM327) podłączany przez Bluetooth albo Wi-Fi. Aplikacja tylko odczytuje dane z samochodu i nie zmienia ustawień
sterowników. Jedyny wyjątek to skasowanie zapisanych błędów, i to wyłącznie na wyraźne polecenie użytkownika.

## Jakie dane przetwarza aplikacja
- **Dane z samochodu** odczytane przez adapter OBD: temperatury, ilość sadzy, przebieg, stan wypalania,
  kody błędów i numer VIN. Numer VIN służy tylko do zapamiętania ustawień osobno dla każdego auta.
- **Logi pracy** (zapis komunikacji z adapterem) zapisywane w pamięci telefonu.
- **Ustawienia i kalibracje** aplikacji (np. wyuczone wartości dla danego auta) zapisywane w pamięci telefonu.
- **Nagrania dźwięku**: tylko gdy użytkownik sam nagra własny dźwięk powiadomienia w ustawieniach.
  Nagranie zostaje w telefonie.

## Gdzie trafiają dane
Dane zostają **w telefonie**. Aplikacja nie ma kont użytkowników, reklam, statystyk ani analityki
i nie sprzedaje ani nie przekazuje danych firmom trzecim.

Dane opuszczają telefon tylko wtedy, gdy użytkownik sam o tym zdecyduje, w jeden z poniższych sposobów:

- **„Wyślij logi autorowi”** (przycisk w Ustawieniach) oraz – w wersji testowej, po zgodzie na funkcję
  „Pomóż dodać moje auto” – pytanie po zamknięciu aplikacji, czy wysłać logi. Po stuknięciu przycisku
  paczka logów jest przesyłana szyfrowanym połączeniem (HTTPS) do skryptu Google Apps Script autora.
  Skrypt zapisuje ją w folderze na Dysku Google autora i przesyła e-mailem na adres autora.
  Jeśli telefon nie ma w tej chwili internetu, wysyłka zostanie powtórzona automatycznie, gdy internet wróci.
  Bez stuknięcia przycisku nic nie jest wysyłane. Zgodę na funkcję „Pomóż dodać moje auto” można
  w każdej chwili wycofać w Ustawieniach („Zakończ pomoc”).
- **„Kopia danych”** (Ustawienia): przycisk „Wyślij kopię autorowi” przesyła tak samo jak wyżej plik
  z ustawieniami, kalibracjami i ostatnimi logami. Przycisk „Udostępnij plik” otwiera systemowe okno
  „Udostępnij” – użytkownik sam wybiera program i odbiorcę.
- **Ręczne udostępnienie logu** przez systemowe okno „Udostępnij”, np. e-mailem.

**Kopia zapasowa** (Ustawienia → „Kopia danych” → „Zapisz kopię zapasową”) to plik dla samego użytkownika:
zapisuje się tam, gdzie użytkownik wybierze (pamięć telefonu, własny Dysk), i nie jest wysyłany do autora.
Służy do przywrócenia ustawień po ponownej instalacji albo na nowym telefonie.

Przed każdą wysyłką aplikacja usuwa z logów numer VIN i nazwy Bluetooth samochodów. W „Kopii danych”
dodatkowo zastępuje adresy urządzeń Bluetooth oznaczeniami typu „AUTO1”, „MAC1”.

Przesłane dane służą tylko do znalezienia i poprawienia błędów aplikacji oraz dodawania obsługi kolejnych
samochodów. Autor nie udostępnia ich nikomu i usuwa je, gdy nie są już potrzebne albo na prośbę
użytkownika (kontakt niżej).

## Uprawnienia
- **Bluetooth**: połączenie ze sparowanym adapterem OBD i rozpoznanie połączenia z samochodem.
- **Urządzenia w pobliżu / sieć lokalna**: połączenie z adapterem OBD przez Wi-Fi (Android 17 i nowsze).
- **Internet i stan sieci**: połączenie z adapterem OBD przez Wi-Fi oraz – po stuknięciu przycisku
  wysyłki – przesłanie logów autorowi.
- **Powiadomienia i praca w tle**: pokazywanie stanu DPF podczas jazdy.
- **Mikrofon**: tylko do nagrania własnego dźwięku na żądanie użytkownika.
- **Wyświetlanie nad innymi aplikacjami**: opcjonalny pływający wskaźnik stanu DPF.

## Usuwanie danych
**Dane w telefonie:** odinstalowanie aplikacji ZojsDPF albo wyczyszczenie jej danych w ustawieniach telefonu
usuwa wszystkie dane zapisane w telefonie (logi, ustawienia, kalibracje, nagrania).

**Dane przesłane autorowi** (paczki logów i kopie danych):
1. Napisz e-mail na adres **zojsan@gmail.com** z tematem „ZojsDPF – usunięcie danych”.
2. Podaj przybliżoną datę wysyłki, model telefonu i samochodu – nie trzeba podawać żadnych innych danych.
3. Autor usunie wszystkie pasujące paczki (z Dysku Google i z poczty) w ciągu 30 dni i potwierdzi to e-mailem.

Bez prośby przesłane paczki są przechowywane tylko tak długo, jak są potrzebne do poprawienia błędów
i dodania obsługi samochodu, najdłużej 2 lata.

## Zastrzeżenie
Odczyty pokazywane przez aplikację mają charakter orientacyjny i mogą różnić się od rzeczywistości
w zależności od samochodu i adaptera. Aplikacja nie zastępuje diagnostyki w warsztacie. Autor nie odpowiada
za szkody wynikające z korzystania z aplikacji. Kasowanie błędów odbywa się na wyraźne polecenie
i odpowiedzialność użytkownika.

## Kontakt
Pytania dotyczące prywatności: zojsan@gmail.com
