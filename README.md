# Home Assistant SRNE Modbus Integration

Home Assistant custom component for monitoring and controlling SRNE (Sunriver New Energy) hybrid solar inverters via Modbus RTU over RS485.

## Features

- Real-time monitoring of solar inverter data
- Support for Modbus RTU communication over RS485
- Read key parameters including:
  - PV input voltage and current
  - Battery voltage, current, and SOC
  - AC output voltage, current, and power
  - Grid voltage and frequency
  - Load power and consumption
  - Operating modes and status
  - Daily/total energy statistics
- Control inverter settings (if supported by your model)
- Automatic entity discovery in Home Assistant
- Energy dashboard integration

## Supported Devices

This integration is designed to work with SRNE hybrid solar inverters that support Modbus communication, including but not limited to:

- SRNE Hybrid Solar Inverters (HF/ML series)
- Compatible OEM models (MakeSkyBlue, PowMR, EASUN)

**Note:** Verify that your specific model supports Modbus RTU communication. Check your inverter manual or contact the manufacturer.

## Hardware Requirements

### RS485 to USB/Ethernet Adapter

You need a hardware adapter to connect your Home Assistant device to the inverter's RS485 port. Common options include:

- USB to RS485 converter (e.g., FTDI-based adapters)
- Ethernet to RS485 gateway
- Waveshare RS485/USB adapters

### Wiring Connection

The SRNE inverter typically uses RJ45 connector for RS485 communication:

- **Pin 4 (Blue)** → RS485 **A+**
- **Pin 5 (White-Blue)** → RS485 **B-**

**Important:** Always verify the pinout in your inverter's manual before connecting!

### Connection Diagram

```
SRNE Inverter                    RS485 Adapter
┌─────────────┐                  ┌──────────────┐
│             │                  │              │
│ RJ45 Pin 4  ├──────────────────┤ A+ (or D+)   │
│  (Blue)     │                  │              │
│             │                  │              │
│ RJ45 Pin 5  ├──────────────────┤ B- (or D-)   │
│(White-Blue) │                  │              │
└─────────────┘                  └──────────────┘
                                        │
                                        │ USB
                                        │
                                        ▼
                                Home Assistant
                                   Device
```

### Serial Port Settings

- **Baud Rate:** 9600
- **Data Bits:** 8
- **Stop Bits:** 1
- **Parity:** None
- **Slave Address:** 1 (default, configurable on some models)

## Installation

### HACS Installation (Recommended)

1. Open HACS in Home Assistant
2. Go to "Integrations"
3. Click the three dots in the top right corner
4. Select "Custom repositories"
5. Add this repository URL and select "Integration" as category
6. Click "Install"
7. Restart Home Assistant

### Manual Installation

1. Copy the `custom_components/ha_srne_modbus` directory to your Home Assistant's `custom_components` directory
2. Restart Home Assistant

## Configuration

### Via Configuration.yaml

Add the following to your `configuration.yaml`:

```yaml
# Example configuration for USB RS485 adapter
modbus:
  - name: srne_inverter
    type: serial
    port: /dev/ttyUSB0
    baudrate: 9600
    bytesize: 8
    parity: N
    stopbits: 1

sensor:
  - platform: modbus
    scan_interval: 10
    sensors:
      # PV Input
      - name: "SRNE PV Voltage"
        slave: 1
        address: 0x0006
        input_type: holding
        unit_of_measurement: "V"
        scale: 0.1
        precision: 1
        device_class: voltage
        state_class: measurement

      - name: "SRNE PV Current"
        slave: 1
        address: 0x0007
        input_type: holding
        unit_of_measurement: "A"
        scale: 0.1
        precision: 1
        device_class: current
        state_class: measurement

      - name: "SRNE PV Power"
        slave: 1
        address: 0x0008
        input_type: holding
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement

      # Battery
      - name: "SRNE Battery Voltage"
        slave: 1
        address: 0x0101
        input_type: holding
        unit_of_measurement: "V"
        scale: 0.1
        precision: 1
        device_class: voltage
        state_class: measurement

      - name: "SRNE Battery Current"
        slave: 1
        address: 0x0102
        input_type: holding
        unit_of_measurement: "A"
        scale: 0.1
        precision: 1
        device_class: current
        state_class: measurement

      - name: "SRNE Battery SOC"
        slave: 1
        address: 0x0100
        input_type: holding
        unit_of_measurement: "%"
        device_class: battery
        state_class: measurement

      # AC Output
      - name: "SRNE AC Output Voltage"
        slave: 1
        address: 0x0213
        input_type: holding
        unit_of_measurement: "V"
        scale: 0.1
        precision: 1
        device_class: voltage
        state_class: measurement

      - name: "SRNE AC Output Current"
        slave: 1
        address: 0x0214
        input_type: holding
        unit_of_measurement: "A"
        scale: 0.1
        precision: 1
        device_class: current
        state_class: measurement

      - name: "SRNE AC Output Power"
        slave: 1
        address: 0x0215
        input_type: holding
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement

      # Grid
      - name: "SRNE Grid Voltage"
        slave: 1
        address: 0x0209
        input_type: holding
        unit_of_measurement: "V"
        scale: 0.1
        precision: 1
        device_class: voltage
        state_class: measurement

      - name: "SRNE Grid Frequency"
        slave: 1
        address: 0x0211
        input_type: holding
        unit_of_measurement: "Hz"
        scale: 0.01
        precision: 2
        device_class: frequency
        state_class: measurement

      # Load
      - name: "SRNE Load Power"
        slave: 1
        address: 0x0212
        input_type: holding
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement

      # Energy Statistics
      - name: "SRNE Daily Energy Generation"
        slave: 1
        address: 0x0218
        input_type: holding
        unit_of_measurement: "kWh"
        scale: 0.1
        precision: 1
        device_class: energy
        state_class: total_increasing

      - name: "SRNE Total Energy Generation"
        slave: 1
        address: 0x021A
        input_type: holding
        data_type: uint32
        unit_of_measurement: "kWh"
        device_class: energy
        state_class: total_increasing
```

### Via UI Configuration

1. Go to Settings → Devices & Services
2. Click "Add Integration"
3. Search for "Modbus"
4. Follow the setup wizard

## Register Map Reference

The configuration above uses common register addresses based on the SRNE Modbus protocol. However, register addresses may vary between models and firmware versions.

**Important:** Always consult your inverter's specific Modbus protocol documentation for accurate register addresses!

Common protocol versions:
- SRNE Hybrid Solar Inverter MODBUS Protocol V1.7
- SRNE PV Inverter RS485 MODBUS Communication Protocol V1.00

## Troubleshooting

### No data or connection timeout

1. **Verify wiring:** Double-check RS485 A+/B- connections
2. **Check permissions:** Ensure Home Assistant has access to the serial port
   ```bash
   ls -l /dev/ttyUSB0
   sudo usermod -a -G dialout homeassistant
   ```
3. **Test connectivity:** Use a Modbus testing tool to verify communication
4. **Verify slave address:** Check if your inverter uses address 1 (default) or another
5. **Check baud rate:** Some models may use 115200 instead of 9600

### Incorrect values

1. **Verify register addresses:** Check your inverter's Modbus protocol documentation
2. **Adjust scaling factors:** Different models may use different scale values
3. **Check data types:** Some registers may be uint16, others uint32

### RS485 adapter not detected

```bash
# List USB devices
lsusb

# List serial ports
ls -l /dev/ttyUSB* /dev/ttyACM*

# Check dmesg for connection issues
dmesg | grep tty
```

### Enable Modbus debug logging

Add to `configuration.yaml`:

```yaml
logger:
  default: info
  logs:
    homeassistant.components.modbus: debug
    pymodbus: debug
```

## Energy Dashboard Integration

To add your SRNE inverter to the Home Assistant Energy Dashboard:

1. Go to Settings → Dashboards → Energy
2. Click "Add Solar Production"
3. Select "SRNE Daily Energy Generation" or "SRNE Total Energy Generation"
4. Configure additional sensors as needed

## Project Structure

```
ha-srne-modbus/
├── custom_components/
│   └── ha_srne_modbus/
│       ├── __init__.py
│       ├── manifest.json
│       ├── sensor.py
│       └── const.py
├── docs/
│   ├── register_map.md
│   └── wiring_guide.md
├── examples/
│   └── configuration.yaml
├── README.md
├── LICENSE
└── CONTRIBUTING.md
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Resources

### Official Documentation
- [SRNE Official Website](http://www.srnesolar.com/)
- SRNE Hybrid Solar Inverter MODBUS Protocol V1.7
- SRNE PV Inverter RS485 MODBUS Communication Protocol V1.00

### Related Projects
- [wills106/homeassistant-solax-modbus](https://github.com/wills106/homeassistant-solax-modbus) - Multi-brand inverter support including SRNE
- [Home Assistant Modbus Integration](https://www.home-assistant.io/integrations/modbus/)

### Community
- [Home Assistant Community Forum](https://community.home-assistant.io/)
- [DIY Solar Power Forum](https://diysolarforum.com/)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Disclaimer

This integration is not officially affiliated with or endorsed by SRNE (Sunriver New Energy). Use at your own risk. Always consult your inverter's manual and follow safety guidelines when working with electrical equipment.

## Credits

Developed by the Home Assistant community. Special thanks to all contributors and to the developers of similar projects that helped inform this integration.

## Support

If you find this integration helpful, please:
- Star this repository
- Report issues on GitHub
- Share your experience with the community
- Contribute improvements

---

**Version:** 1.0.0
**Last Updated:** October 2025
