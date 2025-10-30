# ESPHome SRNE/HESP Inverter Modbus Integration

Integracja falowników hybrydowych SRNE/HESP z Home Assistant poprzez ESPHome i Modbus RTU.

English: ESPHome configuration for SRNE/HESP hybrid inverters integration with Home Assistant via Modbus RTU protocol.

## 📋 Spis treści / Table of Contents

- [Funkcje / Features](#funkcje--features)
- [Wymagania sprzętowe / Hardware Requirements](#wymagania-sprzętowe--hardware-requirements)
- [Schemat połączeń / Wiring Diagram](#schemat-połączeń--wiring-diagram)
- [Instalacja / Installation](#instalacja--installation)
- [Konfiguracja / Configuration](#konfiguracja--configuration)
- [Dostępne sensory / Available Sensors](#dostępne-sensory--available-sensors)
- [Rozwiązywanie problemów / Troubleshooting](#rozwiązywanie-problemów--troubleshooting)

## 🚀 Funkcje / Features

### Odczyt danych z falownika:
- **Bateria**: napięcie, prąd, moc, SOC (stan naładowania), temperatura
- **Panele PV**: napięcie, prąd, moc, dzienna produkcja energii
- **Obciążenie**: napięcie, prąd, moc, dzienny pobór energii
- **Sieć**: napięcie, częstotliwość
- **Falownik**: temperatura, tryb pracy
- **Statystyki WiFi**: siła sygnału, adres IP

### English:
- **Battery**: voltage, current, power, SOC (state of charge), temperature
- **PV Panels**: voltage, current, power, daily energy production
- **Load**: voltage, current, power, daily energy consumption
- **Grid**: voltage, frequency
- **Inverter**: temperature, working mode
- **WiFi Statistics**: signal strength, IP address

## 🔧 Wymagania sprzętowe / Hardware Requirements

### Niezbędne komponenty / Required Components:

1. **ESP32** (zalecany/recommended) lub ESP8266
2. **Konwerter RS485 do TTL** / **RS485 to TTL Converter**
   - MAX485
   - MAX3485
   - Moduł RS485 z automatyczną kontrolą kierunku / RS485 module with auto direction control
3. **Falownik SRNE/HESP** z portem komunikacyjnym / **SRNE/HESP Inverter** with communication port
4. **Kabel do połączenia z falownikiem** / **Cable for inverter connection** (zwykle RJ45 lub terminal block)

### Zalecane / Recommended:
- Zasilacz 5V dla ESP32 / 5V power supply for ESP32
- Stabilizator napięcia (jeśli zasilanie z falownika) / Voltage regulator (if powered from inverter)

## 📐 Schemat połączeń / Wiring Diagram

### Połączenie ESP32 z modułem RS485:

```
ESP32              RS485 Module         SRNE Inverter
-----              ------------         --------------
GPIO17 (TX)  --->  DI (TX)
GPIO16 (RX)  <---  RO (RX)
GPIO4        --->  DE/RE
GND          --->  GND          --->   GND (B-)
3.3V         --->  VCC
                   A+           --->   A+ (485+)
                   B-           --->   B- (485-)
```

### Ważne uwagi / Important Notes:

⚠️ **Polaryzacja RS485** / **RS485 Polarity**:
- A+ (lub D+) podłącz do A+ na falowniku
- B- (lub D-) podłącz do B- na falowniku

⚠️ **Zasilanie** / **Power Supply**:
- Moduł RS485 może być zasilany z 3.3V lub 5V (sprawdź specyfikację)
- Nie podłączaj VCC RS485 bezpośrednio do falownika

⚠️ **Poziomy napięcia** / **Voltage Levels**:
- ESP32 pracuje na 3.3V - użyj modułu RS485 kompatybilnego z 3.3V
- Lub użyj konwertera poziomów logicznych

### Fizyczne połączenie z falownikiem / Physical Connection to Inverter:

Falowniki SRNE mają zwykle:
1. **Port RJ45** (CAT5/CAT6) - najczęściej używany
2. **Terminal block** - alternatywne połączenie

#### Pinout RJ45 dla SRNE (typowy):
```
Pin 1: NC
Pin 2: NC
Pin 3: GND
Pin 4: A+ (485+)
Pin 5: B- (485-)
Pin 6: NC
Pin 7: NC
Pin 8: NC
```

**⚠️ Sprawdź instrukcję swojego modelu falownika - pinout może się różnić!**

## 📥 Instalacja / Installation

### Krok 1: Przygotowanie środowiska / Step 1: Environment Setup

```bash
# Zainstaluj ESPHome (jeśli jeszcze nie masz)
pip install esphome

# Sklonuj to repozytorium
git clone https://github.com/yourusername/ha-srne-modbus.git
cd ha-srne-modbus
```

### Krok 2: Konfiguracja secrets / Step 2: Configure Secrets

```bash
# Skopiuj przykładowy plik secrets
cp secrets.yaml.example secrets.yaml

# Edytuj secrets.yaml i wypełnij swoimi danymi
nano secrets.yaml
```

Wygeneruj klucz szyfrowania API:
```bash
openssl rand -base64 32
```

### Krok 3: Dostosowanie konfiguracji / Step 3: Customize Configuration

Edytuj plik `srne-inverter.yaml` i dostosuj:

```yaml
substitutions:
  device_name: srne-inverter      # Zmień na swoją nazwę
  friendly_name: "SRNE Inverter"  # Przyjazna nazwa
  modbus_address: "1"             # Adres Modbus falownika (zwykle 1)

uart:
  tx_pin: GPIO17  # Dostosuj do swojego ESP32
  rx_pin: GPIO16

modbus:
  flow_control_pin: GPIO4  # Pin DE/RE dla RS485
```

### Krok 4: Kompilacja i wgranie / Step 4: Compile and Upload

```bash
# Pierwsza instalacja przez USB
esphome run srne-inverter.yaml

# Lub osobno kompilacja i upload
esphome compile srne-inverter.yaml
esphome upload srne-inverter.yaml
```

Po pierwszym wgraniu możesz aktualizować przez WiFi (OTA).

### Krok 5: Dodanie do Home Assistant / Step 5: Add to Home Assistant

1. Przejdź do **Ustawienia** → **Urządzenia i usługi** / Go to **Settings** → **Devices & Services**
2. ESPHome automatycznie wykryje nowe urządzenie / ESPHome will automatically discover the new device
3. Kliknij **Konfiguruj** i wprowadź klucz API / Click **Configure** and enter the API key

## 📊 Dostępne sensory / Available Sensors

### Bateria / Battery
- `battery_voltage` - Napięcie baterii (V)
- `battery_current` - Prąd baterii (A)
- `battery_power` - Moc baterii (W)
- `battery_soc` - Stan naładowania (%)
- `battery_temperature` - Temperatura baterii (°C)

### Panele PV / Solar Panels
- `pv_voltage` - Napięcie PV (V)
- `pv_current` - Prąd PV (A)
- `pv_power` - Moc PV (W)
- `daily_pv_energy` - Dzienna produkcja (kWh)

### Obciążenie / Load
- `load_voltage` - Napięcie obciążenia (V)
- `load_current` - Prąd obciążenia (A)
- `load_power` - Moc obciążenia (W)
- `daily_load_energy` - Dzienny pobór (kWh)

### Sieć / Grid
- `grid_voltage` - Napięcie sieci (V)
- `grid_frequency` - Częstotliwość sieci (Hz)

### Falownik / Inverter
- `inverter_temperature` - Temperatura falownika (°C)
- `working_mode` - Tryb pracy (tekstowy)

### System
- `wifi_signal` - Siła sygnału WiFi (dBm)
- `ip_address` - Adres IP urządzenia
- `status` - Status połączenia

## 🔍 Rozwiązywanie problemów / Troubleshooting

### Problem: Brak komunikacji z falownikiem / No Communication with Inverter

**Rozwiązanie:**
1. Sprawdź połączenie A+ i B- (spróbuj zamienić) / Check A+ and B- connection (try swapping)
2. Zweryfikuj adres Modbus (zwykle 1) / Verify Modbus address (usually 1)
3. Sprawdź prędkość transmisji (domyślnie 9600) / Check baud rate (default 9600)
4. Włącz DEBUG w loggerze i sprawdź logi / Enable DEBUG in logger and check logs

```yaml
logger:
  level: DEBUG
```

### Problem: Błędne odczyty / Incorrect Readings

**Rozwiązanie:**
1. Adresy rejestrów mogą różnić się w zależności od modelu / Register addresses may differ by model
2. Sprawdź dokumentację Modbus swojego modelu falownika / Check Modbus documentation for your inverter model
3. Dostosuj filtry (multiply, offset) / Adjust filters (multiply, offset)

### Problem: ESP32 się restartuje / ESP32 Keeps Restarting

**Rozwiązanie:**
1. Sprawdź zasilanie - może być za słabe / Check power supply - may be too weak
2. Dodaj kondensator 100µF na zasilaniu / Add 100µF capacitor on power supply
3. Wyłącz UART logging / Disable UART logging:

```yaml
logger:
  baud_rate: 0
```

### Problem: Nie ma niektórych sensorów / Some Sensors Missing

**Rozwiązanie:**
Nie wszystkie modele SRNE wspierają wszystkie rejestry. Możesz:
1. Zakomentować nieobsługiwane sensory / Comment out unsupported sensors
2. Sprawdzić dokumentację Modbus dla swojego modelu / Check Modbus documentation for your model

## 📝 Dostosowanie dla różnych modeli / Customization for Different Models

Różne modele SRNE mogą mieć różne adresy rejestrów. Najczęstsze serie:
- **HPS** (Hybrid Power System)
- **ML** (ML Series)
- **HP** (High Power Series)

**Sprawdź dokumentację Modbus dla swojego modelu!** / **Check Modbus documentation for your model!**

Typowe dokumenty:
- SRNE Modbus Protocol
- Instrukcja komunikacji RS485
- Register Map

## 🤝 Wkład / Contributing

Jeśli masz inny model SRNE i chcesz dodać konfigurację:
1. Fork repozytorium
2. Dodaj swoją konfigurację w osobnym pliku
3. Stwórz Pull Request z opisem modelu

## 📄 Licencja / License

MIT License - zobacz plik LICENSE

## ⚠️ Zastrzeżenia / Disclaimer

- Ten projekt nie jest oficjalnie powiązany z SRNE
- Używasz na własne ryzyko
- Zawsze postępuj zgodnie z instrukcjami producenta
- Nieprawidłowe podłączenie może uszkodzić sprzęt

---

## 🆘 Pomoc / Support

Jeśli potrzebujesz pomocy:
1. Sprawdź sekcję [Troubleshooting](#rozwiązywanie-problemów--troubleshooting)
2. Otwórz Issue na GitHub z:
   - Modelem falownika
   - Logami z ESPHome (DEBUG level)
   - Opisem problemu

## 📚 Przydatne linki / Useful Links

- [ESPHome Documentation](https://esphome.io/)
- [Home Assistant](https://www.home-assistant.io/)
- [Modbus Protocol](https://modbus.org/)
- [SRNE Official Site](http://www.srne.com/)

---

**Powodzenia z integracją! / Good luck with your integration!** 🎉
