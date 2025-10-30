# Troubleshooting Guide

This guide helps resolve common issues with the SRNE Modbus integration for Home Assistant.

## Table of Contents

- [Quick Diagnostic Checklist](#quick-diagnostic-checklist)
- [Connection Issues](#connection-issues)
- [Communication Errors](#communication-errors)
- [Data Issues](#data-issues)
- [Performance Issues](#performance-issues)
- [Advanced Debugging](#advanced-debugging)

---

## Quick Diagnostic Checklist

Before diving into detailed troubleshooting, check these basics:

- [ ] Inverter is powered on and operational
- [ ] RS485 cable is properly connected (A+/B- not reversed)
- [ ] USB adapter is plugged in and detected by system
- [ ] Serial port exists (`/dev/ttyUSB0` or similar)
- [ ] Home Assistant user has serial port permissions
- [ ] Modbus configuration in `configuration.yaml` is correct
- [ ] No other application is using the serial port
- [ ] Baud rate matches inverter setting (usually 9600)
- [ ] Slave address matches inverter setting (usually 1)

---

## Connection Issues

### Issue: Serial Port Not Found

**Symptoms:**
```
ERROR: Could not open port /dev/ttyUSB0: [Errno 2] No such file or directory
```

**Solutions:**

1. **Check if device is connected:**
   ```bash
   # List USB devices
   lsusb

   # List serial devices
   ls -l /dev/ttyUSB* /dev/ttyACM* /dev/serial/by-id/*
   ```

2. **Check dmesg for connection:**
   ```bash
   # View recent kernel messages
   dmesg | tail -50

   # Should show something like:
   # usb 1-1.3: new full-speed USB device number 5 using xhci_hcd
   # usb 1-1.3: New USB device found, idVendor=0403, idProduct=6001
   # ftdi_sio 1-1.3:1.0: FTDI USB Serial Device converter detected
   # usb 1-1.3: FTDI USB Serial Device converter now attached to ttyUSB0
   ```

3. **Try different USB port:**
   - Some USB ports may not provide enough power
   - Try USB 2.0 port instead of USB 3.0 if issues persist

4. **Check adapter driver:**
   ```bash
   # For FTDI adapters
   lsmod | grep ftdi_sio

   # For CH340 adapters
   lsmod | grep ch341
   ```

5. **Device name may vary:**
   - Instead of `/dev/ttyUSB0`, try `/dev/ttyACM0`
   - Or use persistent name: `/dev/serial/by-id/usb-FTDI_*`

### Issue: Permission Denied

**Symptoms:**
```
ERROR: Could not open port /dev/ttyUSB0: [Errno 13] Permission denied
```

**Solutions:**

1. **Add user to dialout group:**
   ```bash
   # Add homeassistant user to dialout group
   sudo usermod -a -G dialout homeassistant

   # Verify group membership
   groups homeassistant
   ```

2. **Restart Home Assistant:**
   ```bash
   # For supervised installation
   ha core restart

   # For Docker
   docker restart homeassistant

   # For core installation
   systemctl restart home-assistant@homeassistant
   ```

3. **Check file permissions:**
   ```bash
   ls -l /dev/ttyUSB0
   # Should show: crw-rw---- 1 root dialout
   ```

4. **Temporary fix for testing:**
   ```bash
   # Not recommended for permanent solution
   sudo chmod 666 /dev/ttyUSB0
   ```

### Issue: Device Disappears After Reboot

**Symptoms:**
- Works after manual connection
- Stops working after system reboot
- Device name changes (ttyUSB0 becomes ttyUSB1)

**Solutions:**

1. **Use persistent device naming:**
   ```yaml
   modbus:
     - name: srne_inverter
       type: serial
       port: /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A12345-if00-port0
       # Instead of: /dev/ttyUSB0
   ```

2. **Find persistent name:**
   ```bash
   ls -l /dev/serial/by-id/
   ```

3. **Create udev rule:**
   ```bash
   # Create file: /etc/udev/rules.d/99-srne-modbus.rules
   SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", SYMLINK+="srne_modbus"

   # Reload udev rules
   sudo udevadm control --reload-rules
   sudo udevadm trigger

   # Now use: /dev/srne_modbus in configuration
   ```

---

## Communication Errors

### Issue: Timeout Errors

**Symptoms:**
```
ERROR: Modbus Error: [Timeout] No response received
```

**Solutions:**

1. **Check physical wiring:**
   - Verify A+/B- connections are correct
   - Try swapping A+ and B- if no response

2. **Increase timeout:**
   ```yaml
   modbus:
     - name: srne_inverter
       type: serial
       port: /dev/ttyUSB0
       timeout: 5           # Increase from default 3
   ```

3. **Verify baud rate:**
   ```yaml
   modbus:
     - name: srne_inverter
       type: serial
       port: /dev/ttyUSB0
       baudrate: 9600      # Try 115200 if 9600 doesn't work
   ```

4. **Check slave address:**
   ```yaml
   sensor:
     - name: "Test Sensor"
       slave: 1            # Try values 1-10 if unsure
   ```

5. **Test with modpoll:**
   ```bash
   # Install modpoll
   sudo apt-get install mbpoll

   # Test reading register 0x0100 (Battery SOC)
   mbpoll -a 1 -b 9600 -t 4 -r 257 -c 1 /dev/ttyUSB0
   ```

6. **Check for other applications:**
   ```bash
   # Check what's using the serial port
   lsof /dev/ttyUSB0
   ```

### Issue: CRC Check Failed

**Symptoms:**
```
ERROR: Modbus Error: [Invalid Message] CRC check failed
```

**Solutions:**

1. **Check cable quality:**
   - Use shielded twisted pair for longer runs
   - Keep away from AC power lines
   - Check for damaged cable

2. **Add delay between requests:**
   ```yaml
   sensor:
     - platform: modbus
       scan_interval: 10   # Increase interval
   ```

3. **Check cable length:**
   - Maximum recommended: 1000m (3280ft)
   - For longer runs: use repeaters
   - Add termination resistors (120Ω)

4. **Verify electrical noise:**
   - Route cable away from motors, fluorescent lights
   - Use isolated RS485 adapter
   - Ground shield at one end only

### Issue: Partial Data or Intermittent Errors

**Symptoms:**
- Works sometimes, fails randomly
- Some sensors update, others don't
- Connection drops periodically

**Solutions:**

1. **Enable retry on error:**
   ```yaml
   modbus:
     - name: srne_inverter
       type: serial
       port: /dev/ttyUSB0
       close_comm_on_error: true
       retry_on_empty: true
   ```

2. **Reduce scan frequency:**
   ```yaml
   sensor:
     - platform: modbus
       scan_interval: 30   # Increase from 10
   ```

3. **Split sensors into multiple platforms:**
   ```yaml
   sensor:
     # Group 1: Critical sensors (fast update)
     - platform: modbus
       scan_interval: 10
       sensors:
         - name: "Battery SOC"
           # ... config

     # Group 2: Non-critical sensors (slow update)
     - platform: modbus
       scan_interval: 60
       sensors:
         - name: "Total Energy"
           # ... config
   ```

4. **Check USB power:**
   - Some adapters need external power
   - Try powered USB hub
   - Ensure adequate current supply

---

## Data Issues

### Issue: Wrong or Nonsensical Values

**Symptoms:**
- Battery voltage shows 655.35V
- Values are 10x or 100x too large/small
- Negative values where positive expected

**Solutions:**

1. **Check scale factor:**
   ```yaml
   sensor:
     - name: "Battery Voltage"
       scale: 0.1          # Adjust based on your model
       precision: 1
   ```

2. **Verify data type:**
   ```yaml
   sensor:
     - name: "Battery Current"
       data_type: int16    # Use int16 for signed values
       # Not: uint16
   ```

3. **Check register address:**
   - Addresses may vary by model
   - Consult your inverter's Modbus protocol document
   - Try addresses from `docs/register_map.md`

4. **Verify byte order:**
   ```yaml
   sensor:
     - name: "Total Energy"
       data_type: uint32
       swap: word          # Try if values are incorrect
   ```

### Issue: Values Not Updating

**Symptoms:**
- Sensors show unavailable
- Last update time is old
- Values are stuck

**Solutions:**

1. **Check Home Assistant logs:**
   ```yaml
   logger:
     default: info
     logs:
       homeassistant.components.modbus: debug
   ```

2. **Verify sensor configuration:**
   ```yaml
   sensor:
     - name: "Battery SOC"
       state_class: measurement  # Ensures updates are recorded
   ```

3. **Check if register is read-only:**
   - Some registers only update when inverter is active
   - Some registers need specific conditions to update

4. **Force update:**
   ```bash
   # Restart Home Assistant
   ha core restart
   ```

### Issue: Energy Dashboard Not Working

**Symptoms:**
- Sensors don't appear in energy dashboard
- Energy values reset unexpectedly
- Negative energy values

**Solutions:**

1. **Use correct state_class:**
   ```yaml
   sensor:
     - name: "Today PV Generation"
       state_class: total_increasing  # For cumulative energy
       device_class: energy
   ```

2. **Ensure sensor is not resetting:**
   - Daily values should reset at midnight
   - Total values should never decrease
   - Use `total_increasing` for lifetime totals

3. **Check units:**
   ```yaml
   sensor:
     - name: "PV Generation"
       unit_of_measurement: "kWh"  # Energy dashboard expects kWh or Wh
       device_class: energy
   ```

---

## Performance Issues

### Issue: High CPU Usage

**Symptoms:**
- Home Assistant slow
- High CPU load
- System freezes

**Solutions:**

1. **Reduce scan frequency:**
   ```yaml
   sensor:
     - platform: modbus
       scan_interval: 30   # Instead of 5 or 10
   ```

2. **Disable unnecessary sensors:**
   - Comment out sensors you don't use
   - Keep only essential sensors active

3. **Use recorder exclusions:**
   ```yaml
   recorder:
     exclude:
       entities:
         - sensor.srne_fault_code
         - sensor.srne_warning_code
   ```

### Issue: Database Growing Too Large

**Symptoms:**
- `home-assistant_v2.db` file very large
- Slow queries
- Disk space issues

**Solutions:**

1. **Exclude high-frequency sensors:**
   ```yaml
   recorder:
     exclude:
       entity_globs:
         - sensor.srne_*_temperature
   ```

2. **Reduce history duration:**
   ```yaml
   recorder:
     purge_keep_days: 7  # Keep only 7 days
   ```

3. **Use statistics instead of raw data:**
   ```yaml
   sensor:
     - platform: statistics
       name: "Battery Voltage Average"
       entity_id: sensor.srne_battery_voltage
       sampling_size: 100
   ```

---

## Advanced Debugging

### Enable Detailed Logging

```yaml
logger:
  default: info
  logs:
    # Modbus component
    homeassistant.components.modbus: debug
    homeassistant.components.modbus.modbus: debug

    # PyModbus library
    pymodbus: debug
    pymodbus.client: debug
    pymodbus.factory: debug
    pymodbus.framer: debug
    pymodbus.transaction: debug
```

### Test Connection with Python

```python
#!/usr/bin/env python3
from pymodbus.client import ModbusSerialClient
import logging

# Enable debug logging
logging.basicConfig()
log = logging.getLogger()
log.setLevel(logging.DEBUG)

# Configure client
client = ModbusSerialClient(
    port='/dev/ttyUSB0',
    baudrate=9600,
    bytesize=8,
    parity='N',
    stopbits=1,
    timeout=3
)

# Connect
if client.connect():
    print("✓ Connected successfully!")

    # Test reading Battery SOC (register 0x0100 = 256)
    print("\nReading Battery SOC...")
    result = client.read_holding_registers(0x0100, 1, slave=1)

    if not result.isError():
        print(f"✓ Battery SOC: {result.registers[0]}%")
    else:
        print(f"✗ Error: {result}")

    # Test reading Battery Voltage (register 0x0101 = 257)
    print("\nReading Battery Voltage...")
    result = client.read_holding_registers(0x0101, 1, slave=1)

    if not result.isError():
        voltage = result.registers[0] * 0.1
        print(f"✓ Battery Voltage: {voltage}V")
    else:
        print(f"✗ Error: {result}")

    client.close()
else:
    print("✗ Failed to connect!")
```

### Monitor Serial Communication

```bash
# Install minicom
sudo apt-get install minicom

# Monitor serial port
minicom -D /dev/ttyUSB0 -b 9600

# Settings in minicom:
# - Press Ctrl+A, then Z for help
# - Press Ctrl+A, then O for options
# - Configure: 9600 8N1, no hardware flow control
```

### USB-to-RS485 Adapter Test

```bash
# Test loopback (connect A+ to A+ and B- to B-)
echo "test" > /dev/ttyUSB0
cat /dev/ttyUSB0
# Should echo back "test"
```

### Check System Resources

```bash
# Check CPU usage
top
htop

# Check memory
free -h

# Check disk space
df -h

# Check USB power
lsusb -v | grep -E "idVendor|idProduct|MaxPower"
```

---

## Getting Help

If you're still experiencing issues:

1. **Gather information:**
   - Inverter model and firmware version
   - RS485 adapter type
   - Connection method (USB/Ethernet)
   - Home Assistant version
   - Error logs with debug enabled

2. **Check existing issues:**
   - Search GitHub issues for similar problems
   - Check Home Assistant community forum

3. **Create detailed bug report:**
   - Include configuration (remove sensitive data)
   - Include relevant log excerpts
   - Describe what you've already tried
   - Include photos of wiring if relevant

4. **Useful information to include:**
   ```bash
   # Home Assistant version
   ha core info

   # System info
   ha supervisor info

   # USB devices
   lsusb

   # Serial ports
   ls -l /dev/ttyUSB* /dev/ttyACM*

   # Test with mbpoll
   mbpoll -a 1 -b 9600 -t 4 -r 257 -c 1 /dev/ttyUSB0
   ```

---

## Common Error Messages Explained

| Error | Meaning | Common Causes |
|-------|---------|---------------|
| `No such file or directory` | Serial port doesn't exist | Device not connected, wrong port name |
| `Permission denied` | No access to serial port | User not in dialout group |
| `Timeout` | No response from device | Wrong wiring, wrong baud rate, wrong slave address |
| `CRC check failed` | Data corruption | Electrical noise, bad cable, EMI |
| `Invalid register` | Register doesn't exist | Wrong address, unsupported register |
| `Illegal function` | Operation not supported | Trying to write to read-only register |
| `Device busy` | Port in use | Another app using serial port |

---

## Preventive Maintenance

To avoid future issues:

1. **Use quality cables:** Avoid cheap unshielded cables
2. **Secure connections:** Ensure all connections are tight
3. **Route cables properly:** Keep away from power lines
4. **Regular backups:** Backup your configuration
5. **Monitor logs:** Check for warnings regularly
6. **Keep firmware updated:** Update inverter firmware when available
7. **Document changes:** Note any configuration changes

---

## Resources

- [Home Assistant Modbus Documentation](https://www.home-assistant.io/integrations/modbus/)
- [PyModbus Documentation](https://pymodbus.readthedocs.io/)
- [RS485 Standard (TIA-485-A)](https://www.ti.com/lit/an/slla070d/slla070d.pdf)
- [Modbus Protocol Specification](https://modbus.org/docs/Modbus_Application_Protocol_V1_1b3.pdf)

---

**Last Updated:** October 2025
