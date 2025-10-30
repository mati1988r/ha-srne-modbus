# SRNE Modbus Register Map

This document provides a detailed register map for SRNE hybrid solar inverters. Register addresses may vary between models and firmware versions. Always verify with your specific inverter's Modbus protocol documentation.

## Protocol Information

- **Protocol:** Modbus RTU
- **Baud Rate:** 9600 (some models: 115200)
- **Data Bits:** 8
- **Stop Bits:** 1
- **Parity:** None
- **Default Slave Address:** 1 (configurable on some models)
- **Function Codes:** 03 (Read Holding Registers), 06 (Write Single Register), 16 (Write Multiple Registers)

## Data Types

| Type | Bytes | Description | Range |
|------|-------|-------------|-------|
| uint16 | 2 | Unsigned 16-bit integer | 0 - 65535 |
| int16 | 2 | Signed 16-bit integer | -32768 - 32767 |
| uint32 | 4 | Unsigned 32-bit integer (high word first) | 0 - 4294967295 |

## Register Map

### Device Information (0x0000 - 0x0005)

| Address | Name | Type | R/W | Unit | Scale | Description |
|---------|------|------|-----|------|-------|-------------|
| 0x0000 | Device Model Code | uint16 | R | - | 1 | Device model identifier |
| 0x0001 | Rated Power | uint16 | R | W | 1 | Inverter rated power |
| 0x0002 | Software Version | uint16 | R | - | 1 | Firmware version (BCD format) |
| 0x0003 | Hardware Version | uint16 | R | - | 1 | Hardware version (BCD format) |

### PV (Photovoltaic) Input (0x0006 - 0x0020)

| Address | Name | Type | R/W | Unit | Scale | Description |
|---------|------|------|-----|------|-------|-------------|
| 0x0006 | PV1 Voltage | uint16 | R | V | 0.1 | First PV string voltage |
| 0x0007 | PV1 Current | uint16 | R | A | 0.1 | First PV string current |
| 0x0008 | PV1 Power | uint16 | R | W | 1 | First PV string power |
| 0x0009 | PV2 Voltage | uint16 | R | V | 0.1 | Second PV string voltage (dual MPPT models) |
| 0x000A | PV2 Current | uint16 | R | A | 0.1 | Second PV string current (dual MPPT models) |
| 0x000B | PV2 Power | uint16 | R | W | 1 | Second PV string power (dual MPPT models) |
| 0x000C | Total PV Power | uint16 | R | W | 1 | Combined PV power from all strings |

### Battery (0x0100 - 0x0120)

| Address | Name | Type | R/W | Unit | Scale | Description |
|---------|------|------|-----|------|-------|-------------|
| 0x0100 | Battery SOC | uint16 | R | % | 1 | State of charge |
| 0x0101 | Battery Voltage | uint16 | R | V | 0.1 | Battery terminal voltage |
| 0x0102 | Battery Current | int16 | R | A | 0.1 | Charge(+) / Discharge(-) current |
| 0x0103 | Battery Power | int16 | R | W | 1 | Charge(+) / Discharge(-) power |
| 0x0104 | Battery Temperature | int16 | R | °C | 0.1 | Battery temperature |
| 0x0105 | Battery Status | uint16 | R | - | 1 | Battery operating status |

### Battery Status Bits (0x0105)

| Bit | Description |
|-----|-------------|
| 0 | Battery overvoltage |
| 1 | Battery undervoltage |
| 2 | Battery over-discharge |
| 3 | Battery temperature high |
| 4 | Battery temperature low |
| 5-15 | Reserved |

### Grid/AC Input (0x0200 - 0x0220)

| Address | Name | Type | R/W | Unit | Scale | Description |
|---------|------|------|-----|------|-------|-------------|
| 0x0200 | Grid Voltage L1 | uint16 | R | V | 0.1 | Grid phase 1 voltage |
| 0x0201 | Grid Current L1 | uint16 | R | A | 0.1 | Grid phase 1 current |
| 0x0202 | Grid Power L1 | uint16 | R | W | 1 | Grid phase 1 power |
| 0x0203 | Grid Voltage L2 | uint16 | R | V | 0.1 | Grid phase 2 voltage (3-phase models) |
| 0x0204 | Grid Current L2 | uint16 | R | A | 0.1 | Grid phase 2 current (3-phase models) |
| 0x0205 | Grid Power L2 | uint16 | R | W | 1 | Grid phase 2 power (3-phase models) |
| 0x0206 | Grid Voltage L3 | uint16 | R | V | 0.1 | Grid phase 3 voltage (3-phase models) |
| 0x0207 | Grid Current L3 | uint16 | R | A | 0.1 | Grid phase 3 current (3-phase models) |
| 0x0208 | Grid Power L3 | uint16 | R | W | 1 | Grid phase 3 power (3-phase models) |
| 0x0209 | Grid Voltage | uint16 | R | V | 0.1 | Grid voltage (single phase) |
| 0x020A | Grid Current | uint16 | R | A | 0.1 | Grid current (single phase) |
| 0x020B | Grid Power | uint16 | R | W | 1 | Grid power (single phase) |
| 0x020C | Grid Frequency | uint16 | R | Hz | 0.01 | Grid frequency |

### Load/Output (0x0210 - 0x0230)

| Address | Name | Type | R/W | Unit | Scale | Description |
|---------|------|------|-----|------|-------|-------------|
| 0x0210 | Load Voltage | uint16 | R | V | 0.1 | Load output voltage |
| 0x0211 | Load Current | uint16 | R | A | 0.1 | Load output current |
| 0x0212 | Load Power | uint16 | R | W | 1 | Load active power |
| 0x0213 | Load Frequency | uint16 | R | Hz | 0.01 | Load output frequency |
| 0x0214 | Load Apparent Power | uint16 | R | VA | 1 | Load apparent power |
| 0x0215 | Load Power Factor | int16 | R | - | 0.001 | Load power factor |
| 0x0216 | Load Percentage | uint16 | R | % | 1 | Load percentage of rated power |

### Energy Statistics (0x0218 - 0x0240)

| Address | Name | Type | R/W | Unit | Scale | Description |
|---------|------|------|-----|------|-------|-------------|
| 0x0218 | Today PV Generation | uint16 | R | kWh | 0.1 | Today's PV energy generation |
| 0x0219 | Today Load Consumption | uint16 | R | kWh | 0.1 | Today's load energy consumption |
| 0x021A | Total PV Generation | uint32 | R | kWh | 1 | Lifetime PV energy generation (high word) |
| 0x021B | Total PV Generation (low) | uint32 | R | kWh | 1 | Lifetime PV energy generation (low word) |
| 0x021C | Total Load Consumption | uint32 | R | kWh | 1 | Lifetime load consumption (high word) |
| 0x021D | Total Load Consumption (low) | uint32 | R | kWh | 1 | Lifetime load consumption (low word) |
| 0x021E | Today Battery Charge | uint16 | R | kWh | 0.1 | Today's battery charge energy |
| 0x021F | Today Battery Discharge | uint16 | R | kWh | 0.1 | Today's battery discharge energy |
| 0x0220 | Total Battery Charge | uint32 | R | kWh | 1 | Lifetime battery charge energy |
| 0x0222 | Total Battery Discharge | uint32 | R | kWh | 1 | Lifetime battery discharge energy |
| 0x0224 | Today Grid Import | uint16 | R | kWh | 0.1 | Today's grid import energy |
| 0x0225 | Today Grid Export | uint16 | R | kWh | 0.1 | Today's grid export energy |
| 0x0226 | Total Grid Import | uint32 | R | kWh | 1 | Lifetime grid import energy |
| 0x0228 | Total Grid Export | uint32 | R | kWh | 1 | Lifetime grid export energy |

### System Status (0x0300 - 0x0320)

| Address | Name | Type | R/W | Unit | Scale | Description |
|---------|------|------|-----|------|-------|-------------|
| 0x0300 | Working Mode | uint16 | R | - | 1 | Current operating mode |
| 0x0301 | Fault Code 1 | uint16 | R | - | 1 | Primary fault code |
| 0x0302 | Fault Code 2 | uint16 | R | - | 1 | Secondary fault code |
| 0x0303 | Warning Code | uint16 | R | - | 1 | Warning status code |
| 0x0304 | Inverter Temperature | int16 | R | °C | 0.1 | Internal inverter temperature |
| 0x0305 | DC/DC Temperature | int16 | R | °C | 0.1 | DC-DC converter temperature |

### Working Mode Values (0x0300)

| Value | Mode | Description |
|-------|------|-------------|
| 0 | Standby | System in standby mode |
| 1 | Battery Mode | Running on battery only |
| 2 | Line Mode | Running on grid/AC input |
| 3 | PV Mode | Running on solar power |
| 4 | Hybrid Mode | Mixed power sources |
| 5 | Charge Mode | Charging battery |
| 6 | Fault Mode | System fault detected |

### Configuration Registers (0x1000 - 0x1100) - Read/Write

| Address | Name | Type | R/W | Unit | Scale | Description |
|---------|------|------|-----|------|-------|-------------|
| 0x1000 | Output Voltage Setting | uint16 | R/W | V | 0.1 | AC output voltage setpoint |
| 0x1001 | Output Frequency Setting | uint16 | R/W | Hz | 0.01 | AC output frequency setpoint |
| 0x1002 | Battery Type | uint16 | R/W | - | 1 | Battery chemistry type |
| 0x1003 | Battery Capacity | uint16 | R/W | Ah | 1 | Battery capacity setting |
| 0x1004 | Battery Charge Voltage | uint16 | R/W | V | 0.1 | Maximum charge voltage |
| 0x1005 | Battery Float Voltage | uint16 | R/W | V | 0.1 | Float charge voltage |
| 0x1006 | Battery Low Voltage Cutoff | uint16 | R/W | V | 0.1 | Low voltage disconnect |
| 0x1007 | Battery Charge Current Limit | uint16 | R/W | A | 0.1 | Maximum charge current |
| 0x1008 | Battery Discharge Current Limit | uint16 | R/W | A | 0.1 | Maximum discharge current |
| 0x1009 | Grid Charge Enable | uint16 | R/W | - | 1 | Allow grid to charge battery (0=No, 1=Yes) |
| 0x100A | Priority Setting | uint16 | R/W | - | 1 | Power source priority |

### Battery Type Values (0x1002)

| Value | Type |
|-------|------|
| 0 | AGM |
| 1 | Flooded |
| 2 | Gel |
| 3 | Lithium (LiFePO4) |
| 4 | User Defined |

### Priority Setting Values (0x100A)

| Value | Priority |
|-------|----------|
| 0 | Utility First (Grid priority) |
| 1 | Solar First (PV priority) |
| 2 | Battery First (SBU - Solar, Battery, Utility) |

## Fault Codes

### Fault Code 1 (0x0301)

| Code | Description |
|------|-------------|
| 0x00 | No fault |
| 0x01 | Fan fault |
| 0x02 | Over temperature |
| 0x03 | Battery voltage too high |
| 0x04 | Battery voltage too low |
| 0x05 | Output short circuit |
| 0x06 | Output voltage too high |
| 0x08 | Overload timeout |
| 0x09 | Bus voltage too high |
| 0x0A | Bus soft start failed |
| 0x0B | Main relay failed |
| 0x51 | Over current |
| 0x58 | Output voltage low |

## Example: Reading 32-bit Values

Some registers store 32-bit values across two consecutive 16-bit registers. The high word comes first.

**Example: Total PV Generation (0x021A-0x021B)**

```
High Word (0x021A): 0x0002
Low Word (0x021B):  0x5B8D

Total Value = (0x0002 << 16) + 0x5B8D = 154509 kWh
```

In Home Assistant configuration:

```yaml
sensor:
  - name: "Total PV Generation"
    slave: 1
    address: 0x021A
    input_type: holding
    data_type: uint32  # Reads both 0x021A and 0x021B
    unit_of_measurement: "kWh"
    device_class: energy
    state_class: total_increasing
```

## Model-Specific Variations

Different SRNE models may have variations in their register maps. Known variations:

### HF Series (High Frequency)
- Supports dual MPPT (PV1 and PV2 registers)
- Extended temperature monitoring

### ML Series (Line Frequency)
- Single MPPT only
- Some registers may be at different addresses

### Protocol Versions
- **V1.00:** Original protocol, basic functionality
- **V1.5:** Added energy statistics registers
- **V1.7:** Added dual MPPT support, enhanced configuration

## Notes

1. **Read Before Write:** Always read current configuration before modifying settings
2. **Verify Range:** Ensure values are within safe ranges for your battery type
3. **Factory Reset:** Some inverters have a factory reset register - use with caution
4. **Broadcast Address:** Address 0xFF broadcasts to all devices on the bus
5. **Register Access:** Some registers are read-only, attempting to write will return an error

## Testing Registers

You can test register access using command-line tools:

```bash
# Read a single holding register (address 0x0100, slave 1)
modpoll -m rtu -a 1 -r 257 -c 1 -t 4 /dev/ttyUSB0

# Read multiple registers (starting at 0x0100, read 10 registers)
modpoll -m rtu -a 1 -r 257 -c 10 -t 4 /dev/ttyUSB0

# Write a single register (address 0x1000, value 230.0V = 2300)
modpoll -m rtu -a 1 -r 4097 -t 4 /dev/ttyUSB0 2300
```

## References

- SRNE Hybrid Solar Inverter MODBUS Protocol V1.7
- SRNE PV Inverter RS485 MODBUS Communication Protocol V1.00
- Modbus Application Protocol Specification V1.1b3

## Disclaimer

This register map is compiled from various sources and community testing. Always verify with your specific inverter model's official documentation. Incorrect register access or configuration changes can damage your equipment. Use at your own risk.

---

**Last Updated:** October 2025
**Protocol Versions Covered:** V1.00, V1.5, V1.7
