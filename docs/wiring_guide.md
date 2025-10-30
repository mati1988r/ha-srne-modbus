# SRNE Modbus RS485 Wiring Guide

This guide provides detailed instructions for connecting your SRNE hybrid solar inverter to Home Assistant via RS485 Modbus.

## Safety Warning

**DANGER: Electrical Hazard**

- Always disconnect AC and DC power before making connections
- Work with qualified personnel if unsure
- Follow local electrical codes and regulations
- Improper wiring can damage equipment or cause injury
- This guide is for informational purposes only

## Overview

SRNE inverters communicate using the Modbus RTU protocol over an RS485 serial bus. To connect to Home Assistant, you need:

1. SRNE Inverter with RS485 port
2. RS485 to USB/Ethernet adapter
3. Proper cabling
4. Home Assistant installation

## Hardware Components

### 1. SRNE Inverter RS485 Port

Most SRNE inverters have an RJ45 connector labeled "RS485" or "COM":

```
  RJ45 Connector Pinout (looking at socket on inverter)

  ┌─────────────────┐
  │ 1 2 3 4 5 6 7 8 │
  └─────────────────┘

  Pin 1: Not used
  Pin 2: Not used
  Pin 3: Not used
  Pin 4: RS485 A+ (Blue wire)
  Pin 5: RS485 B- (White-Blue wire)
  Pin 6: Not used
  Pin 7: Not used
  Pin 8: Not used
```

**Important:** Pin assignments may vary by model. Check your inverter's manual!

### 2. RS485 to USB Adapter

Recommended adapters:

#### USB Adapters
- **FTDI-based USB to RS485:** High quality, stable drivers
- **CH340-based USB to RS485:** Budget option, ensure proper drivers
- **Waveshare USB to RS485:** Popular, well-supported
- **Industrial USB to RS485 with isolation:** Best for long distances

#### Ethernet Adapters (TCP Modbus)
- **USR-TCP232-304:** Serial to Ethernet converter
- **Waveshare RS485 to Ethernet:** Direct TCP Modbus support
- **Industrial Modbus TCP Gateway:** Professional option

### 3. Cabling

**For short distances (<5m):**
- Standard Ethernet cable (Cat5e or better)
- Or 2-wire twisted pair cable

**For longer distances (>5m):**
- Shielded twisted pair cable
- 18-22 AWG wire gauge
- 120Ω termination resistor (for long runs or multiple devices)

## Wiring Diagrams

### Setup 1: Direct USB Connection (Most Common)

```
┌──────────────────┐                    ┌────────────────────┐
│  SRNE Inverter   │                    │  USB to RS485      │
│                  │                    │    Adapter         │
│  RJ45 RS485 Port │                    │                    │
│                  │    Ethernet Cable  │                    │
│  Pin 4 (Blue)    ├────────────────────┤ A+ / D+ / Data+    │
│  Pin 5 (Wh-Blue) ├────────────────────┤ B- / D- / Data-    │
│                  │                    │                    │
└──────────────────┘                    └─────────┬──────────┘
                                                  │
                                                  │ USB Cable
                                                  │
                                        ┌─────────▼──────────┐
                                        │  Home Assistant    │
                                        │  Device            │
                                        │  /dev/ttyUSB0      │
                                        └────────────────────┘
```

### Setup 2: Ethernet/TCP Modbus Connection

```
┌──────────────────┐                    ┌────────────────────┐
│  SRNE Inverter   │                    │  RS485 to Ethernet │
│                  │                    │     Gateway        │
│  RJ45 RS485 Port │    Ethernet Cable  │                    │
│  Pin 4 (Blue)    ├────────────────────┤ A+ / D+            │
│  Pin 5 (Wh-Blue) ├────────────────────┤ B- / D-            │
└──────────────────┘                    └─────────┬──────────┘
                                                  │
                                                  │ Ethernet
                                                  │
                                        ┌─────────▼──────────┐
                                        │  Network Switch    │
                                        │  or Router         │
                                        └─────────┬──────────┘
                                                  │
                                                  │ Network
                                                  │
                                        ┌─────────▼──────────┐
                                        │  Home Assistant    │
                                        │  192.168.1.x       │
                                        └────────────────────┘
```

### Setup 3: Multiple Devices on RS485 Bus

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ SRNE Inverter│    │ Battery BMS  │    │ Other Device │
│   (Slave 1)  │    │  (Slave 2)   │    │  (Slave 3)   │
│              │    │              │    │              │
│ A+ ┌────┬────┼────┼────┬────┬────┼────┼────┬─────────┼──── A+
│    │    │    │    │    │    │    │    │    │         │
│ B- └────┴────┼────┼────┴────┴────┼────┼────┴─────────┼──── B-
└──────────────┘    └──────────────┘    └──────────────┘
                                                        │
                                              ┌─────────▼────────┐
                                              │ USB to RS485     │
                                              │ Adapter          │
                                              └─────────┬────────┘
                                                        │
                                              ┌─────────▼────────┐
                                              │ Home Assistant   │
                                              └──────────────────┘

Note: Each device must have a unique slave address!
      Use 120Ω termination resistors at both ends of the bus.
```

## Step-by-Step Installation

### Method 1: Using Ethernet Cable (Easiest)

**What you need:**
- Ethernet cable (Cat5e or better)
- Wire strippers or small knife
- USB to RS485 adapter

**Steps:**

1. **Prepare the cable:**
   ```
   Standard T568B Ethernet Wire Colors:
   Pin 1: White-Orange
   Pin 2: Orange
   Pin 3: White-Green
   Pin 4: Blue          ← We need this
   Pin 5: White-Blue    ← We need this
   Pin 6: Green
   Pin 7: White-Brown
   Pin 8: Brown
   ```

2. **Cut one end of the Ethernet cable:**
   - Keep the RJ45 connector on one end (for inverter)
   - Cut and strip the other end
   - Expose about 1cm of the Blue and White-Blue wires

3. **Connect to RS485 adapter:**
   - Blue wire → A+ (or D+ or Data+)
   - White-Blue wire → B- (or D- or Data-)

4. **Verify polarity:**
   - Some adapters label A/B instead of +/-
   - A = A+ (positive)
   - B = B- (negative)

5. **Test connection:**
   - Plug RJ45 into inverter
   - Connect USB to Home Assistant device
   - Check for /dev/ttyUSB0 (or similar)

### Method 2: Using Dedicated RS485 Cable

**What you need:**
- Shielded twisted pair cable (2 wires + shield)
- RJ45 connector + crimp tool (optional)
- USB to RS485 adapter
- Soldering iron (optional, for secure connections)

**Steps:**

1. **Prepare twisted pair cable:**
   - Strip outer jacket
   - Identify the two wires (often red/black or white/blue)
   - Strip 5mm from each wire end

2. **Connect to inverter:**

   **Option A - RJ45 Connector:**
   - Crimp RJ45 connector with wires on pins 4 and 5
   - Wire 1 → Pin 4
   - Wire 2 → Pin 5

   **Option B - Terminal Block (if available):**
   - Some inverters have screw terminals
   - Connect directly to A+ and B- terminals

3. **Connect to RS485 adapter:**
   - Wire 1 → A+
   - Wire 2 → B-
   - Shield → Ground (if adapter has ground terminal)

4. **Secure connections:**
   - Screw terminals: Tighten firmly
   - Solder: Apply heat shrink tubing
   - Verify no loose strands

## Wiring Best Practices

### Do's

✅ **Use twisted pair cable** - Reduces electromagnetic interference
✅ **Keep cable away from AC lines** - Maintain 30cm+ separation
✅ **Use shielded cable for long runs** - Better noise immunity
✅ **Ground the shield at ONE end only** - Prevents ground loops
✅ **Double-check polarity** - A+ to A+, B- to B-
✅ **Use proper wire gauge** - 18-22 AWG for most installations
✅ **Test with multimeter** - Verify continuity before powering on
✅ **Label connections** - Mark A+ and B- clearly

### Don'ts

❌ **Don't mix up A+ and B-** - Will not work (though usually won't damage)
❌ **Don't run parallel to AC power cables** - Causes interference
❌ **Don't use excessive cable length** - Keep under 1000m (3280ft)
❌ **Don't ground shield at both ends** - Creates ground loops
❌ **Don't use untwisted cable for long runs** - Poor noise rejection
❌ **Don't skip termination resistors** - Needed for long buses or multiple devices

## Termination Resistors

### When to use termination resistors:

- Cable runs longer than 50m (164ft)
- Multiple devices on the bus
- High baud rates (>19200)
- Experiencing communication errors

### How to install:

```
Start of Bus                                    End of Bus
     │                                               │
     │         ┌──────────────────┐                  │
   [120Ω]──────┤   RS485 Bus      ├────────────[120Ω]
     │         └──────────────────┘                  │
     │                                               │
  Master                                         Last Device
  (HA)                                           (Inverter)
```

Connect 120Ω resistor between A+ and B- at both ends of the bus.

## Verifying Hardware Connection

### 1. Check Physical Connection

```bash
# List USB devices
lsusb

# Should show something like:
# Bus 001 Device 005: ID 0403:6001 Future Technology Devices International, Ltd FT232 Serial (UART) IC
```

### 2. Check Serial Port

```bash
# List serial devices
ls -l /dev/ttyUSB* /dev/ttyACM*

# Should show:
# /dev/ttyUSB0
```

### 3. Check Permissions

```bash
# Check current user's groups
groups

# Add user to dialout group if needed
sudo usermod -a -G dialout homeassistant

# Reboot or restart Home Assistant
```

### 4. Test with Modbus Poll Tool

```bash
# Install mbpoll (example for Debian/Ubuntu)
sudo apt-get install mbpoll

# Test reading register 0x0100 (Battery SOC)
mbpoll -a 1 -b 9600 -t 4 -r 257 -c 1 /dev/ttyUSB0

# Expected output:
# mbpoll 1.0 - FieldTalk(tm) Modbus(R) Master Simulator
# Protocol configuration: Modbus RTU
# Slave configuration...: address = [1]
# Reading holding registers from 257:
# [257]: 95  (Battery SOC = 95%)
```

## Common Wiring Issues

### Issue 1: No Communication

**Symptoms:** No response, timeout errors

**Possible causes:**
- Reversed A+/B- wiring
- Wrong baud rate
- Wrong slave address
- Cable too long
- Faulty adapter

**Solutions:**
1. Swap A+ and B- wires
2. Verify baud rate (try 9600 and 115200)
3. Check inverter slave address setting
4. Shorten cable or add repeater
5. Test adapter with known working device

### Issue 2: Intermittent Communication

**Symptoms:** Works sometimes, random errors

**Possible causes:**
- EMI from AC power lines
- Poor connections
- Cable too long without termination
- Ground loops

**Solutions:**
1. Route cable away from AC lines
2. Check all connections are tight
3. Add termination resistors
4. Use shielded cable, ground at one end only
5. Check for damaged cable insulation

### Issue 3: Wrong Data Values

**Symptoms:** Nonsensical readings

**Possible causes:**
- Wrong register addresses
- Wrong data type (uint16 vs uint32)
- Wrong scaling factor
- Wrong slave address

**Solutions:**
1. Verify register map for your model
2. Check if register is 16-bit or 32-bit
3. Adjust scale parameter
4. Confirm correct slave address

## Adapter-Specific Notes

### USB to RS485 Adapters

**Generic CH340:**
- Driver: Usually built into modern Linux kernels
- Device: /dev/ttyUSB0
- Quality: Variable, check reviews

**FTDI-based:**
- Driver: Built into Linux kernel
- Device: /dev/ttyUSB0
- Quality: Generally reliable, more expensive

**Waveshare USB to RS485:**
- Driver: Standard USB-Serial driver
- Device: /dev/ttyUSB0
- Quality: Good, popular choice
- Note: Ensure you select the correct model (A, B, or C)

### Ethernet to RS485 Adapters

**USR-TCP232-304:**
- Protocol: Modbus TCP or RTU-over-TCP
- Configuration: Web interface at 192.168.0.7 (default)
- Setup: Configure baud rate, port, and protocol mode

**Waveshare RS485 to Ethernet:**
- Protocol: Modbus TCP
- Configuration: Web interface
- Note: Supports multiple virtual serial ports

## Testing the Connection

### Quick Test Script

```python
#!/usr/bin/env python3
from pymodbus.client import ModbusSerialClient

# Configure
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
    print("Connected successfully!")

    # Read Battery SOC (register 0x0100 = 256)
    result = client.read_holding_registers(0x0100, 1, slave=1)

    if not result.isError():
        print(f"Battery SOC: {result.registers[0]}%")
    else:
        print(f"Error reading: {result}")

    client.close()
else:
    print("Failed to connect!")
```

## Pinout Reference Card

```
╔════════════════════════════════════════════════════╗
║          SRNE RS485 Quick Reference                ║
╠════════════════════════════════════════════════════╣
║                                                    ║
║  RJ45 PINOUT (Standard):                          ║
║  Pin 4 (Blue) ────────► RS485 A+ (Data+)          ║
║  Pin 5 (White-Blue) ──► RS485 B- (Data-)          ║
║                                                    ║
║  SERIAL SETTINGS:                                  ║
║  • Baud Rate: 9600                                 ║
║  • Data Bits: 8                                    ║
║  • Parity: None                                    ║
║  • Stop Bits: 1                                    ║
║  • Slave Address: 1 (default)                      ║
║                                                    ║
║  ADAPTER LABELS (may vary):                        ║
║  A+ = D+ = Data+ = T/R+                            ║
║  B- = D- = Data- = T/R-                            ║
║                                                    ║
╚════════════════════════════════════════════════════╝
```

## Additional Resources

- [RS485 Standard Specification](https://www.ti.com/lit/an/slla070d/slla070d.pdf)
- [Modbus RTU Protocol](https://modbus.org/docs/Modbus_over_serial_line_V1_02.pdf)
- [SRNE Official Documentation](http://www.srnesolar.com/)

## Support

If you're still having issues:
1. Check the GitHub issues for similar problems
2. Post your wiring setup, photos, and error logs
3. Include your inverter model and adapter type
4. Join the Home Assistant community forum

---

**Safety First:** Always prioritize safety over convenience. If unsure, consult a qualified electrician.

**Last Updated:** October 2025
