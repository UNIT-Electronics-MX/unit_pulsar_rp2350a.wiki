# PULSAR RP2350 - Technical Documentation

Welcome! Complete guides to validate and integrate all RP2350 subsystems.

**Platform**: Raspberry Pi RP2350 | **Memory**: 520 KB SRAM + 8 MB PSRAM | **Last Updated**: April 2026



## Chapter Overview

| # | Chapter | Topic | Hardware | Time |
|---|---------|-------|----------|------|
| 0 | [Getting Started](./0-Getting-Started) | Setup & Installation | - | 15 min |
| 1 | [MicroSD Storage](./1-MicroSD-Storage) | File I/O & Logging | Optional | 30 min |
| 2 | [HDMI Video](./2-HDMI-Video) | Graphics & Rendering | Optional | 45 min |
| 3 | [PSRAM Memory](./3-PSRAM-Memory) | External Memory | - | 30 min |
| 4 | [I²C EEPROM](./4-I2C-EEPROM) | Device Communication | Optional | 40 min |
| 5 | [Complete Demo](./5-Complete-Demo) | Full Integration | All | 90 min |
| 6 | [PDM Microphone](./6-PDM-Microphone) | Audio Capture & Streaming | PDM Mic | 35 min |



## Quick Start

### Prerequisites
- Arduino IDE 2.0+ with Arduino-Pico board support
- **CRITICAL**: Set `Tools > PSRAM CS > GPIO 0` before coding

### Installation (2 minutes)
1. Add board URL: `https://raw.githubusercontent.com/UNIT-Electronics/Uelectronics-RP2040-Arduino-Package/main/package_Uelectronics_rp2040_index.json`
2. Install "UNIT Uelectronics RP2040" via Boards Manager
3. Select Board: **Pulsar RP2350**
4. Set PSRAM CS: **GPIO 0**

### First Example
```cpp
#include <udvi_hstx.h>
DVHSTXPinout pinConfig = {14, 18, 16, 12};
DVHSTX16 display(pinConfig, DVHSTX_RESOLUTION_320x240);

void setup() {
  Serial.begin(115200);
  if (!display.begin()) { Serial.println("ERROR"); while(1) delay(100); }
}

void loop() {
  display.fillScreen(0x0000);
  display.fillRect(50, 50, 100, 100, 0xF800);    // Red
  display.fillRect(170, 50, 100, 100, 0x07E0);   // Green
  display.fillRect(50, 170, 100, 100, 0x001F);   // Blue
  display.fillRect(170, 170, 100, 100, 0xFFFF);  // White
  display.setTextSize(2);
  display.setTextColor(0x07FF);
  display.setCursor(80, 10);
  display.print("RP2350");
  delay(1000);
}
```



## Recommended Learning Paths

### New to RP2350?
1. [Chapter 0: Getting Started](./0-Getting-Started) - Setup
2. [Chapter 3: PSRAM Memory](./3-PSRAM-Memory) - Least dependencies
3. [Chapter 2: HDMI Video](./2-HDMI-Video) - Visually rewarding
4. [Chapter 1: MicroSD Storage](./1-MicroSD-Storage) - Data persistence
5. [Chapter 4: I²C EEPROM](./4-I2C-EEPROM) - Sensor integration
6. [Chapter 6: PDM Microphone](./6-PDM-Microphone) - Audio capture
7. [Chapter 5: Complete Demo](./5-Complete-Demo) - Full integration

### Intermediate User?
Start with [Chapter 5](./5-Complete-Demo) and reference others as needed.

### Have Specific Hardware?
- **Only display?** -> Chapters 2 + 5
- **Only storage?** -> Chapters 1 + 5
- **Only sensors?** -> Chapters 4 + 5
- **Only microphone?** -> Chapter 6
- **Everything?** -> Follow all chapters in order



## Hardware Reference

| Subsystem | GPIO | Protocol | Notes |
|-----------|------|----------|-------|
| MicroSD | 2,3,4,7 | SPI | SDIO mapped |
| HDMI | 14,18,16,12 | HSTX | 320×240 RGB565 |
| PSRAM | 0 (CS) | SPI | 8 MB external |
| I²C | 8,9 or 24,25 | I²C | Qwiic standard |
| PDM Mic | DIN=11, CLK=10 | PDM/PIO | MP34DT05TR compatible |


## Common Issues

| Problem | Solution |
|---------|----------|
| PSRAM not accessible | `Tools > PSRAM CS > GPIO 0` + restart IDE |
| Board not detected | Try different USB cable, check Device Manager |
| Display blank | Verify monitor supports 320×240, try different HDMI cable |
| SD card not found | Format as FAT32, check write-protect switch |
| Slow performance | Reduce display FPS to 10, move buffers to PSRAM |



## Documentation Stats

- **Total chapters**: 7
- **Working examples**: 40+
- **Lines of code**: 2,500+
- **Estimated learning time**: 5-6 hours (all chapters)



## Resources

- [RP2350 Datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf)
- [Arduino-Pico Docs](https://arduino-pico.readthedocs.io/)
- [GitHub Repository](https://github.com/Cesarbautista10/pulsar_rp2350)
- [UNIT Electronics](https://github.com/UNIT-Electronics)


## Each Chapter Includes

[OK] Complete working code examples  
[OK] Expected output and test procedures  
[OK] Hardware configuration details  
[OK] Step-by-step tutorials  
[OK] Troubleshooting guides  
[OK] Performance optimization tips  
[OK] Memory considerations  


**Ready?** Start with [Chapter 0: Getting Started](./0-Getting-Started) or jump to any chapter that interests you!

**Questions?** Check the troubleshooting section in each chapter or review the code comments.

 **Happy Coding!**
