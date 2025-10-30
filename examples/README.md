# Przykładowe konfiguracje / Example Configurations

Ten folder zawiera różne warianty konfiguracji dla różnych potrzeb.
This folder contains different configuration variants for different needs.

## 📁 Dostępne pliki / Available Files

### 1. `basic-config.yaml`
**Dla kogo:** Początkujący użytkownicy, minimalna konfiguracja
**For whom:** Beginners, minimal configuration

**Zawiera / Contains:**
- Podstawowe sensory (napięcie, prąd, SOC baterii)
- Moc PV i obciążenia
- Bez zaawansowanych funkcji

**Użyj jeśli / Use if:**
- Chcesz szybko zacząć / Want to start quickly
- Potrzebujesz tylko podstawowych danych / Need only basic data
- Chcesz zmniejszyć obciążenie ESP / Want to reduce ESP load

---

### 2. `ESP8266-config.yaml`
**Dla kogo:** Użytkownicy z ESP8266 (NodeMCU, D1 Mini)
**For whom:** Users with ESP8266 (NodeMCU, D1 Mini)

**Zawiera / Contains:**
- Zoptymalizowane dla ESP8266
- Zmienione piny UART (GPIO1/GPIO3)
- Mniej sensorów (ograniczenia pamięci)
- Dłuższy interval odświeżania (15s)

**Uwagi / Notes:**
- ESP8266 ma mniej pamięci niż ESP32
- Serial logging jest wyłączony (używa tych samych pinów co UART)
- Jeśli potrzebujesz więcej sensorów, użyj ESP32

---

### 3. `srne-inverter.yaml` (główny plik / main file)
**Dla kogo:** Zaawansowani użytkownicy, pełna funkcjonalność
**For whom:** Advanced users, full functionality

**Zawiera / Contains:**
- Wszystkie dostępne sensory
- Bateria, PV, obciążenie, sieć, temperatura
- Liczniki energii
- Tryb pracy falownika

**Użyj jeśli / Use if:**
- Potrzebujesz wszystkich danych
- Masz ESP32 z wystarczającą pamięcią
- Chcesz pełny monitoring

---

## 🔧 Jak używać / How to Use

### Metoda 1: Kopiuj i modyfikuj / Copy and Modify
```bash
# Skopiuj wybrany przykład
cp examples/basic-config.yaml my-inverter.yaml

# Edytuj swojego pliku
nano my-inverter.yaml

# Skompiluj
esphome compile my-inverter.yaml
```

### Metoda 2: Bezpośrednie użycie / Direct Use
```bash
# Użyj bezpośrednio z folderu examples
esphome compile examples/ESP8266-config.yaml
```

---

## 🎯 Porównanie konfiguracji / Configuration Comparison

| Funkcja / Feature | Basic | ESP8266 | Full (main) |
|-------------------|-------|---------|-------------|
| Sensory baterii / Battery sensors | ⚡ 3 | ⚡ 2 | ⚡⚡⚡ 5 |
| Sensory PV / PV sensors | ⚡ 1 | ⚡ 1 | ⚡⚡⚡ 4 |
| Sensory obciążenia / Load sensors | ⚡ 1 | ⚡ 1 | ⚡⚡⚡ 4 |
| Sensory sieci / Grid sensors | ❌ | ❌ | ✅ 2 |
| Temperatura / Temperature | ❌ | ❌ | ✅ 2 |
| Tryb pracy / Working mode | ❌ | ❌ | ✅ |
| Liczniki energii / Energy counters | ❌ | ❌ | ✅ 2 |
| Zużycie pamięci / Memory usage | 🔵 Low | 🔵 Low | 🔴 High |
| Update interval | 10s | 15s | 10s |
| Zalecany ESP / Recommended ESP | ESP32/8266 | ESP8266 | ESP32 |

---

## 🛠️ Dostosowywanie / Customization

### Zmiana pinów UART / Change UART Pins

**ESP32:**
```yaml
uart:
  tx_pin: GPIO17  # Możesz użyć prawie każdego GPIO
  rx_pin: GPIO16  # Can use almost any GPIO
```

**ESP8266:**
```yaml
uart:
  tx_pin: GPIO1   # D10 (TX)
  rx_pin: GPIO3   # D9 (RX)
  # Lub alternatywnie / Or alternatively:
  # tx_pin: GPIO15  # D8
  # rx_pin: GPIO13  # D7
```

### Zmiana częstotliwości odświeżania / Change Update Frequency

```yaml
modbus_controller:
  - id: srne
    update_interval: 30s  # Zmień na 5s, 10s, 30s, 60s itp.
                          # Change to 5s, 10s, 30s, 60s etc.
```

### Dodawanie własnych sensorów / Add Custom Sensors

```yaml
sensor:
  - platform: modbus_controller
    modbus_controller_id: srne
    name: "Mój Custom Sensor"
    register_type: holding
    address: 0x0XXX  # Adres rejestru z dokumentacji Modbus
    unit_of_measurement: "jednostka"
    accuracy_decimals: 2
    filters:
      - multiply: 0.1  # Dostosuj współczynnik
```

---

## 📖 Dodatkowe zasoby / Additional Resources

- [Główny README](../README.md) - Pełna dokumentacja
- [WIRING.txt](../WIRING.txt) - Schemat połączeń
- [ESPHome Documentation](https://esphome.io/)
- [Modbus Protocol](https://en.wikipedia.org/wiki/Modbus)

---

## 💡 Wskazówki / Tips

### Dla początkujących / For Beginners:
1. Zacznij od `basic-config.yaml`
2. Przetestuj połączenie
3. Dodawaj sensory stopniowo

### Dla zaawansowanych / For Advanced:
1. Użyj pełnej konfiguracji
2. Dostosuj adresy rejestrów dla swojego modelu
3. Dodaj własne sensory według potrzeb

### Optymalizacja / Optimization:
- Zwiększ `update_interval` jeśli nie potrzebujesz częstych odczytów
- Usuń sensory, których nie używasz
- Dla ESP8266: ogranicz liczbę sensorów do minimum

---

## ❓ Pytania / Questions

Jeśli masz pytania lub problemy:
If you have questions or problems:

1. Sprawdź [Troubleshooting](../README.md#rozwiązywanie-problemów--troubleshooting)
2. Otwórz Issue na GitHub
3. Dołącz logi z poziomu DEBUG

---

**Powodzenia! / Good luck!** 🎉
