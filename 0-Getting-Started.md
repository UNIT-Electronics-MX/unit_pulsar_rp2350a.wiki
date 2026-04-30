# Getting Started with PULSAR RP2350

Welcome! This guide helps you quickly get up and running with your PULSAR RP2350 board.

## What is PULSAR RP2350?

PULSAR is a development platform based on the Raspberry Pi RP2350 microcontroller featuring:

- **Dual-core ARM Cortex-M33** @ 150 MHz
- **520 KB internal SRAM** + **8 MB external PSRAM** 
- **MicroSD card** interface for file storage
- **HDMI/DVI video output** at 320×240 resolution
- **I²C Qwiic connector** for sensors and EEPROM
- **Robust onboard power management**

## Prerequisites

### Hardware

- PULSAR RP2350 board
- Micro USB cable (for programming)
- HDMI/DVI monitor (optional but recommended)
- MicroSD card (optional)
- I²C devices like EEPROM (optional)

### Software

1. **Arduino IDE 2.0+** - Download from [arduino.cc](https://www.arduino.cc)
2. **Arduino-Pico Board Support** - Install via Board Manager
3. **USB drivers** (usually automatic on Windows)

## Setting Up Arduino IDE

### Step 1: Install Board Support

1. Open **Arduino IDE**
2. Go to **File > Preferences**
3. In "Additional Boards Manager URLs", add:
   ```
   https://raw.githubusercontent.com/UNIT-Electronics/Uelectronics-RP2040-Arduino-Package/main/package_Uelectronics_rp2040_index.json
   ```
4. Click **OK**
5. Open **Tools > Board > Boards Manager**
6. Search for **"pico"**
7. Click **Install** under "UNIT Electronics RP2040"
8. Wait for installation to complete

### Step 2: Select Your Board

1. Go to **Tools > Board > Raspberry Pi Pico/RP2040**
2. Select **"Raspberry Pi Pico 2"** (works for RP2350 too)

### Step 3: Configure PSRAM (CRITICAL)

1. Go to **Tools > PSRAM CS**
2. Select **"GPIO 0"**

 **This step is mandatory** - Without it, your external 8MB memory won't work.

### Step 4: Select Serial Port

1. Connect your board via USB
2. Go to **Tools > Port**
3. Select the COM port (shows "/dev/ttyUSB0" on Linux or "COM3" on Windows)

## Your First Program

### Blink the Onboard LED

Copy this code to test your setup:

```cpp
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(500);
  digitalWrite(LED_BUILTIN, LOW);
  delay(500);
}
```

**Instructions:**
1. Paste the code above into Arduino IDE
2. Click **Upload** (Ctrl+U)
3. Watch the onboard LED
4. You should see it blinking every 500 ms

## How to Use This Documentation

This documentation is organized from the easiest validation to the most complex application.

| Order | Chapter | Focus |
|---|---|---|
| 1 | [Blinking LED](./1-Blinking-LED) | First upload and digital output |
| 2 | [ADC Basics](./2-ADC-Basics) | Analog input reading |
| 3 | [WS2812B Implementation](./3-WS2812B-Implementation) | RGB LED control |
| 4 | [I²C Communication](./4-I2C-Communication) | Scan, BMI270 internal, EEPROM external |
| 5 | [SPI MicroSD](./5-SPI-MicroSD) | SPI bus and file storage |
| 6 | [HDMI Video](./6-HDMI-Video) | Advanced display output |
| 7 | [Complete Application](./7-Complete-Application) | Full integration |
| 8 | [PSRAM Memory](./8-PSRAM-Memory) | Advanced optimization |
| 9 | [PDM Microphone](./9-PDM-Microphone) | Audio capture |

## Recommended Learning Path

For a new board, follow this order:

1. [Chapter 1 - Blinking LED](./1-Blinking-LED)
2. [Chapter 2 - ADC Basics](./2-ADC-Basics)
3. [Chapter 3 - WS2812B Implementation](./3-WS2812B-Implementation)
4. [Chapter 4 - I²C Communication](./4-I2C-Communication)
5. [Chapter 5 - SPI MicroSD](./5-SPI-MicroSD)
6. [Chapter 6 - HDMI Video](./6-HDMI-Video)
7. [Chapter 7 - Complete Application](./7-Complete-Application)

Optional advanced chapters:

- [Chapter 8 - PSRAM Memory](./8-PSRAM-Memory)
- [Chapter 9 - PDM Microphone](./9-PDM-Microphone)

---

## Common Issues & Quick Fixes

### Board Not Detected

**Problem**: Arduino IDE can't find your board

**Solution:**
1. Try different USB cable (some are charge-only)
2. Restart Arduino IDE
3. Check Device Manager (Windows) or `dmesg` (Linux)
4. Update CH340/CP2102 drivers if needed

### PSRAM Not Accessible

**Problem**: "PSRAM CS not defined" error

**Solution:**
1. Go to **Tools > PSRAM CS > GPIO 0**
2. Verify your Arduino-Pico version is recent

### Display Not Working

**Problem**: No image on HDMI monitor

**Solution:**
1. Use a different HDMI cable
2. Verify monitor supports 320×240 resolution
3. Try a powered HDMI hub
4. Check GPIO pin connections (14, 18, 16, 12)

### SD Card Not Detected

**Problem**: SDFS.begin() fails

**Solution:**
1. Format card as FAT32
2. Check card isn't write-protected
3. Test different card if available
4. Verify GPIO pins (2, 3, 4, 7)

### Slow Performance

**Problem**: Everything runs slowly

**Solution:**
1. Reduce display refresh rate (use 10 FPS instead of 33)
2. Move large buffers to PSRAM
3. Reduce Serial.println() calls
4. Check for infinite loops

---

## Need Help?

### Resources

- **[Official RP2350 Datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf)**
- **[Arduino-Pico Documentation](https://arduino-pico.readthedocs.io/)**
- **[GitHub Repository](https://github.com/Cesarbautista10/pulsar_rp2350)**
- **[UNIT Electronics Community](https://github.com/UNIT-Electronics)**

### Ask on Community Forums

- Raspberry Pi Forums
- Arduino Community
- UNIT Electronics Discord (if available)

---

## Tips for Success

### 1. Use Serial Monitor for Debugging

```cpp
Serial.begin(115200);
Serial.println("Debug message");
```

Every example includes Serial output. Open **Tools > Serial Monitor** to see messages.

### 2. Check Memory Early

```cpp
Serial.print("Free RAM: ");
Serial.print(rp2040.getFreeHeap() / 1024);
Serial.println(" KB");
```

Monitor RAM usage to catch memory leaks before they crash your program.

### 3. Test One Subsystem at a Time

Don't try integrating everything at once. Master each chapter independently first.

### 4. Keep Timing Simple at First

Use `delay()` for timing while learning. Advanced timing (millis(), interrupts) come later.

### 5. Read Error Messages Carefully

Most issues are described in Serial Monitor output. Read it thoroughly before asking for help.

---

## What's Next After Learning?

Once you've mastered these chapters, try building:

- **Temperature Data Logger** - Combine PSRAM + MicroSD + I²C temperature sensor
- **System Monitor** - Display performance metrics on HDMI in real-time
- **Internet Radio** - Add WiFi connectivity (with external module)
- **Robotics Controller** - Control motors via PWM and read sensors
- **Music Visualizer** - Combine PDM audio input with HDMI display

---

## Final Checklist

Before you start:

- [ ] Arduino IDE 2.0+ installed
- [ ] Board support (Arduino-Pico) installed
- [ ] PSRAM CS set to GPIO 0
- [ ] USB cable connected
- [ ] Serial port detected in Tools menu
- [ ] You've read one chapter completely

---

 **You're ready!** Pick a chapter and start coding! 

Any questions? Check the troubleshooting section above or refer to the specific chapter for more details.

**Happy Learning!**
