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
2. Select **"Raspberry Pi Pico"** (works for RP2350 too)

### Step 3: Configure PSRAM (CRITICAL)

1. Go to **Tools > PSRAM CS**
2. Select **"GPIO 0"**

 **This step is mandatory** - Without it, your external 8MB memory won't work.

### Step 4: Select Serial Port

1. Connect your board via USB
2. Go to **Tools > Port**
3. Select the COM port (shows "/dev/ttyUSB0" on Linux or "COM3" on Windows)

## Your First Program

### Hello World with HDMI Display

Copy this code to test your setup:

```cpp
#include <udvi_hstx.h>

DVHSTXPinout pinConfig = {14, 18, 16, 12};
DVHSTX16 display(pinConfig, DVHSTX_RESOLUTION_320x240);

void setup() {
  Serial.begin(115200);
  
  if (!display.begin()) {
    Serial.println("ERROR: Display failed");
    while (1) delay(100);
  }
  
  Serial.println("Display initialized!");
}

void loop() {
  // Clear screen
  display.fillScreen(0x0000);
  
  // Draw test pattern
  display.fillRect(50, 50, 100, 100, 0xF800);    // Red
  display.fillRect(170, 50, 100, 100, 0x07E0);   // Green
  display.fillRect(50, 170, 100, 100, 0x001F);   // Blue
  display.fillRect(170, 170, 100, 100, 0xFFFF);  // White
  
  // Draw text
  display.setTextSize(2);
  display.setTextColor(0x07FF);  // Cyan
  display.setCursor(80, 10);
  display.print("RP2350");
  
  delay(1000);
}
```

**Instructions:**
1. Paste the code above into Arduino IDE
2. Click **Upload** (Ctrl+U)
3. Connect an HDMI monitor
4. You should see **colored squares** and **"RP2350"** text on your display

## How to Use This Documentation

This documentation is organized into **5 educational chapters**:

### [Chapter 1: MicroSD Storage](./chapter-01-microsd.md)
Learn to:
- Initialize SD cards
- Write and read files
- List directories
- Implement data logging

**Time to learn**: 30-45 minutes  
**Required hardware**: MicroSD card + slot

---

### [Chapter 2: HDMI/DVI Video](./chapter-02-hdmi-video.md)
Learn to:
- Initialize the HSTX video peripheral
- Draw shapes and text
- Understand RGB565 color encoding
- Optimize rendering performance

**Time to learn**: 40-60 minutes  
**Required hardware**: HDMI monitor

---

### [Chapter 3: External PSRAM Memory](./chapter-03-psram-memory.md)
Learn to:
- Detect available PSRAM
- Allocate static and dynamic memory
- Test memory reliability
- Monitor memory usage

**Time to learn**: 25-35 minutes  
**Required hardware**: None (onboard 8MB chip)

---

### [Chapter 4: I²C Communication & EEPROM](./chapter-04-i2c-eeprom.md)
Learn to:
- Scan the I²C bus
- Read and write EEPROM data
- Handle multiple I²C devices
- Implement data structures in EEPROM

**Time to learn**: 35-50 minutes  
**Required hardware**: EEPROM chip (optional)

---

### [Chapter 5: Complete System Integration](./chapter-05-complete-demo.md)
Learn to:
- Integrate all subsystems
- Manage memory efficiently
- Maintain system stability
- Monitor real-time performance

**Time to learn**: 60-90 minutes  
**Required hardware**: All optional components recommended

---

## Recommended Learning Path

**New to RP2350?** Follow this order:

1. [OK] **Start here**: [Chapter 3 - PSRAM Memory](./chapter-03-psram-memory.md)
   - Best for understanding memory architecture
   - Least hardware dependencies

2. ➜ **Next**: [Chapter 2 - HDMI Video](./chapter-02-hdmi-video.md)
   - Visually rewarding
   - Shows real-time rendering

3. ➜ **Then**: [Chapter 1 - MicroSD Storage](./chapter-01-microsd.md)
   - Data persistence
   - File system operations

4. ➜ **After that**: [Chapter 4 - I²C Communication](./chapter-04-i2c-eeprom.md)
   - Sensor integration
   - External devices

5. [OK] **Finally**: [Chapter 5 - Complete Demo](./chapter-05-complete-demo.md)
   - Put it all together
   - Troubleshoot integration issues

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
