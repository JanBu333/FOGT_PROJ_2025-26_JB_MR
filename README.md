# Bezprzewodowy pomiar temperatury i wilgotnosci (Pico + HC-12 + Raspberry Pi 4)

Projekt sklada sie z dwoch czesci:

- **Raspberry Pi Pico** – nadajnik  
  DHT11 mierzy temperature i wilgotnosc, Pico wysyla dane radiowo przez modul HC-12.

- **Raspberry Pi 4** – odbiornik  
  Odbiera dane z HC-12, wyswietla je na OLED SSD1306, miga dioda i wlacza buzzer przy przekroczeniu progow.

---

## Sprzet

- Raspberry Pi Pico
- Raspberry Pi 4
- 2x modul HC-12
- Czujnik DHT11 (na Pico)
- Wyswietlacz OLED SSD1306 SPI
- Dwie diody LED + rezystory 220–330 R
- Buzzer aktywny

---

## Czesc 1: Raspberry Pi Pico – nadajnik

Plik z kodem: `main.py` na Pico.

### Biblioteki

Na Pico dziala MicroPython. W kodzie uzyte sa:

- `machine` – obsluga pinow GPIO i UART
- `utime` – opoznienia czasowe
- `dht` – wbudowana obsluga czujnika DHT11

Nie trzeba nic instalowac pipem, wystarczy wgrac firmware MicroPython i skrypt.

### Polaczenia

#### DHT11

- VCC → 3.3 V na Pico  
- GND → GND na Pico  
- DATA → GP16 (w kodzie `PIN_DHT = 16`)

#### Dioda LED (sygnal pomiaru)

- Anoda (dluzsza nozka) → rezystor 220–330 R → GP14  
- Katoda (krotsza nozka) → GND

#### Modul HC-12

- VCC → VBUS (5 V z USB, pin 40 lub 39 na Pico)
- GND → GND
- TXD → GP1 (UART0 RX)
- RXD → GP0 (UART0 TX)
- SET → niepodlaczony (modul dziala w trybie normalnym)

### Jak dziala kod nadajnika

Po starcie Pico inicjalizuje piny, UART oraz czujnik DHT11.  
Pierwszy pomiar z DHT11 jest pomijany, bo czujnik potrafi na poczatku zwrocic smieciowe dane.

Nastepnie w petli nieskonczonej:

1. **Migniecie diody**  
   Funkcja `blink()` na krotko ustawia stan wysoki na LED, a potem go gasi.  
   Dzieki temu widac fizycznie, ze wykonywany jest kolejny pomiar.

2. **Pomiar z DHT11**  
   Funkcja `sensor.measure()` pobiera biezaca temperature i wilgotnosc.  
   W razie bledu (np. DHT11 nie zdazy odpowiedziec) wyrzucany jest wyjatek `OSError`, ktory jest lapany w bloku `try/except`.  
   W takim przypadku wypisany jest komunikat o bledzie, ale program dalej pracuje i sprobuje wykonac nastepne pomiary.

3. **Wyslanie danych przez HC-12**  
   Wynik pomiaru jest zamieniany na prosty tekst, np.:

   `T:23.0;H:44.0`

   Funkcja `send_measurement()` sklada ten napis i wysyla go przez UART0, ktory jest fizycznie podlaczony do pinu RXD modulu HC-12.  
   Modul HC-12 nadaje ten tekst radiowo do odbiornika.

4. **Przerwa miedzy pomiarami**  
   Na koncu petli znajduje sie `utime.sleep(MEASURE_INTERVAL)`.  
   Ta wartosc definiuje, co ile sekund wykonywany jest nowy pomiar i wysylana jest nowa linia tekstu.

Dzieki takiemu podejsciu nadajnik jest prosty: jego jedynym zadaniem jest okresowe zebranie danych i ich wyslanie w czytelnym formacie.

---

## Czesc 2: Raspberry Pi 4 – odbiornik

Plik z kodem: `stacja_odbiorcza.py` na Raspberry Pi 4.

### Biblioteki

Na RPi4 wykorzystywany jest zwykly Python 3. Wymagane sa:

- `RPi.GPIO` – sterowanie dioda i buzzerem
- `serial` (pyserial) – komunikacja po UART z HC-12
- `Pillow` – generowanie obrazu dla OLED
- `adafruit-blinka` oraz `adafruit-circuitpython-ssd1306` – obsluga wyswietlacza SSD1306 po SPI

Przykladowa instalacja:

```bash
sudo apt update
sudo apt install -y python3-pip python3-dev python3-smbus i2c-tools python3-pil python3-serial

pip3 install --break-system-packages RPi.GPIO adafruit-blinka adafruit-circuitpython-ssd1306 pillow
```

W `raspi-config` nalezy wlaczyc UART (Serial Port → shell: NO, hardware: YES).  
Po tym port dostepny jest jako `/dev/serial0`.

### Polaczenia

#### Dioda LED

- Anoda (dluzsza nozka) → rezystor 220–330 R → GPIO17  
- Katoda → GND

#### Buzzer

- + → GPIO18  
- – → GND

#### OLED SSD1306 SPI

Zakladamy modul z pinami VCC, GND, DIN, CLK, CS, D/C, RES:

- VCC → 3.3 V
- GND → GND
- DIN → GPIO10 (MOSI)
- CLK → GPIO11 (SCLK)
- CS → GPIO8 (CE0)
- D/C → GPIO25
- RES → GPIO24

#### HC-12

- VCC → 5 V (pin 2 lub 4)
- GND → GND
- TXD → GPIO15 (RX na RPi4)
- RXD → GPIO14 (TX na RPi4)
- SET → niepodlaczony

### Jak dziala kod odbiornika

Po starcie program:

1. **Inicjalizuje GPIO**  
   Ustawia pin LED i BUZZER jako wyjscia, gasi je na start.

2. **Otwiera port szeregowy**  
   Tworzy obiekt `serial.Serial("/dev/serial0", 9600, timeout=1)`.  
   Ten port jest podlaczony do modulu HC-12, ktory odbiera dane z nadajnika.

3. **Inicjalizuje wyswietlacz OLED**  
   Konfiguruje magistrale SPI i piny sterujace, czysci ekran i przygotowuje bufor obrazu z wykorzystaniem Pillow.

4. **Odbiera dane z HC-12**  
   Glowna petla programu korzysta z funkcji `read_remote_with_retries()`.  
   Funkcja ta:
   - kilka razy probuje odczytac linie z `ser.readline()`,
   - dla kazdej niepustej linii wywoluje `parse_line(line)`,
   - sprawdza, czy linia ma format `T:x.x;H:y.y`,
   - jesli format jest prawidlowy, zwraca flage `ok` oraz wartosci temp i wilgotnosci.

   Dzieki temu pojedyncze zaklocone ramki nie rozwalaja pracy programu, tylko sa pomijane.

5. **Sygnalizacja poprawnego odczytu**  
   Jesli odebrano poprawne dane:
   - wywolywane jest `blink_led()`, czyli krotkie migniecie diody na GPIO17,
   - w terminalu wypisywana jest temperatura i wilgotnosc.

6. **Logika alarmu**  
   Odbiornik porownuje otrzymane wartosci z progami:
   - `TEMP_LIMIT` – prog temperatury,
   - `HUM_LIMIT` – prog wilgotnosci.

   Jesli chociaz jedna z wartosci przekracza prog, `alarm` ustawiany jest na `True` i wlaczany jest buzzer poprzez `set_buzzer(True)`.  
   W przeciwnym wypadku buzzer jest wylaczany.

7. **Aktualizacja OLED**  
   Funkcja `update_oled()`:
   - czysci bufor wyswietlacza,
   - wypisuje aktualna temperature i wilgotnosc,
   - na dole ekranu wyswietla stan: `ALARM!` albo `OK`.

   Przy braku poprawnych danych zamiast liczb pojawia sie napis w stylu `Brak danych / HC-12`, a buzzer zostaje wylaczony.

8. **Opoznienie w petli**  
   Na koncu petli znajduje sie `time.sleep(1)`.  
   Nie ma to wplywu na czestotliwosc nadawania (ta zalezy od Pico), ale zmniejsza spam w logach i odciaza procesor.

---

## Podsumowanie

Pico zbiera dane z DHT11 i wysyla je przez HC-12 jako prosty tekst.  
Raspberry Pi 4 odbiera te dane, sprawdza ich poprawnosc i na ich podstawie aktualizuje wyswietlacz oraz steruje dioda i buzzerem.  
Cala komunikacja odbywa sie radiowo, a kod jest napisany tak, zeby dawalo sie go w miare latwo rozbudowac o kolejne czujniki lub dodatkowe funkcje.
