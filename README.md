# Inteligentny system zarządzania chłodzeniem serwerowni

Projekt zaliczeniowy realizowany w ramach przedmiotu **Aplikacje mobilne i wbudowane**.

## 1. Opis projektu

Celem projektu jest opracowanie rozproszonego systemu monitorowania warunków środowiskowych oraz automatycznego zarządzania chłodzeniem serwerowni.

System będzie wykorzystywał mikrokontrolery ESP32 rozmieszczone w różnych punktach pomieszczenia oraz Raspberry Pi pełniące funkcję centralnej jednostki zarządzającej. Komunikacja pomiędzy urządzeniami będzie realizowana bezprzewodowo za pośrednictwem sieci Wi-Fi.

Projekt zakłada początkową realizację prototypu w środowisku symulacyjnym Velxio, a następnie przeniesienie rozwiązania na fizyczne urządzenia z możliwością wdrożenia w uczelnianej serwerowni.

## 2. Cele projektu

- Monitorowanie temperatury i wilgotności w różnych punktach serwerowni.
- Wykrywanie lokalnych obszarów przegrzewania.
- Automatyzacja zarządzania chłodzeniem.
- Ograniczenie ryzyka awarii sprzętu.
- Optymalizacja zużycia energii.
- Centralizacja danych pomiarowych.

## 3. Planowane funkcjonalności

- Cykliczny pomiar temperatury i wilgotności.
- Bezprzewodowa komunikacja pomiędzy urządzeniami.
- Centralne gromadzenie danych pomiarowych.
- Automatyczna regulacja intensywności chłodzenia w prototypie.
- Konfigurowalne progi temperatury.
- Sygnalizacja stanów awaryjnych.
- Wykrywanie utraty komunikacji z mikrokontrolerami.
- Przechowywanie historii pomiarów.
- Panel monitorowania dostępny z poziomu przeglądarki internetowej.

## 4. Architektura systemu

System będzie składał się z trzech głównych warstw:

### Warstwa pomiarowa

Mikrokontrolery ESP32 wyposażone w czujniki temperatury i wilgotności. Ich zadaniem będzie wykonywanie pomiarów oraz przesyłanie danych do centralnej jednostki zarządzającej.

### Warstwa centralna

Raspberry Pi odpowiedzialne za odbieranie, przetwarzanie i przechowywanie danych pomiarowych, analizę parametrów środowiskowych oraz obsługę logiki systemu.

### Warstwa prezentacji

Panel internetowy umożliwiający monitorowanie aktualnych parametrów, analizowanie historii pomiarów, konfigurację systemu oraz wyświetlanie informacji o stanach awaryjnych.

## 5. Planowane komponenty sprzętowe

| Komponent       | Zastosowanie                                          |
| --------------- | ----------------------------------------------------- |
| ESP32           | Odczyt danych z czujników i komunikacja bezprzewodowa |
| Raspberry Pi    | Centralna jednostka zarządzająca                      |
| DHT22           | Pomiar temperatury i wilgotności w prototypie         |
| Wentylatory PWM | Demonstracja regulacji intensywności chłodzenia       |
| Diody LED       | Sygnalizacja stanu urządzenia                         |
| Buzzer          | Sygnalizacja alarmowa                                 |

## 6. Planowane technologie i narzędzia

|                       | Technologia                                       | Zastosowanie |
| --------------------- | ------------------------------------------------- | ------------ |
| C++                   | Programowanie mikrokontrolerów ESP32              |              |
| Python                | Oprogramowanie centralnej jednostki zarządzającej |              |
| Wi-Fi                 | Komunikacja bezprzewodowa                         |              |
| MQTT                  | Wymiana danych pomiędzy urządzeniami              |              |
| PWM                   | Regulacja intensywności chłodzenia                |              |
| SQLite                | Przechowywanie danych pomiarowych                 |              |
| Flask                 | Backend panelu internetowego                      |              |
| HTML, CSS, JavaScript | Interfejs użytkownika                             |              |
| Velxio                | Symulacja i testowanie prototypu                  |              |
| Git / GitHub          | Kontrola wersji i dokumentacja projektu           |              |

## 7. Algorytm zarządzania chłodzeniem

System będzie analizował aktualną temperaturę i na jej podstawie dostosowywał intensywność chłodzenia.

Przykładowe wartości dla prototypu:

| Temperatura  | Intensywność chłodzenia | Alarm |
| ------------ | ----------------------- | ----- |
| Poniżej 25°C | 20%                     | Nie   |
| 25–30°C      | 50%                     | Nie   |
| 30–35°C      | 75%                     | Nie   |
| Od 35°C      | 100%                    | Tak   |

Wartości progowe będą konfigurowalne. Docelowe parametry zostaną ustalone na podstawie testów oraz wymagań środowiska, w którym system będzie wykorzystywany.

## 8. Plan realizacji

- [x] Opracowanie koncepcji i założeń projektu.
- [ ] Przygotowanie prototypu w symulatorze Velxio.
- [ ] Implementacja odczytu danych z czujników.
- [ ] Implementacja algorytmu zarządzania chłodzeniem.
- [ ] Implementacja komunikacji Wi-Fi i MQTT.
- [ ] Konfiguracja Raspberry Pi.
- [ ] Implementacja panelu monitorowania.
- [ ] Uruchomienie systemu na fizycznych urządzeniach.
- [ ] Testy i weryfikacja poprawności działania.
- [ ] Ocena możliwości wdrożenia w uczelnianej serwerowni.

## 9. Aktualny status projektu

Projekt znajduje się na etapie opracowywania założeń oraz planowania architektury systemu.

Dobór komponentów, technologii i szczegóły implementacji mogą ulec zmianie w trakcie realizacji projektu. Ewentualna integracja z rzeczywistym systemem chłodzenia będzie wymagała uzgodnienia z administratorem serwerowni.
