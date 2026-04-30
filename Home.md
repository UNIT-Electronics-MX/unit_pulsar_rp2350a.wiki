# PULSAR RP2350 - Technical Documentation

Welcome! Complete guides to validate and integrate all RP2350 subsystems.

**Platform**: Raspberry Pi RP2350 | **Memory**: 520 KB SRAM + 8 MB PSRAM | **Last Updated**: April 2026



## Chapter Overview

| # | Chapter | Topic | Hardware | Time |
|---|---------|-------|----------|------|
| 0 | [Getting Started](./0-Getting-Started) | Setup & Installation | - | 15 min |
| 1 | [Blinking LED](./1-Blinking-LED) | First Board Validation | - | 10 min |
| 2 | [ADC Basics](./2-ADC-Basics) | Analog Input | Optional | 20 min |
| 3 | [WS2812B Implementation](./3-WS2812B-Implementation) | RGB LED Control | Optional | 25 min |
| 4 | [I²C Communication](./4-I2C-Communication) | Scan, BMI270, EEPROM | Optional | 40 min |
| 5 | [SPI MicroSD](./5-SPI-MicroSD) | SPI Bus and Storage | Optional | 30 min |
| 6 | [HDMI Video](./6-HDMI-Video) | Graphics & Rendering | Optional | 45 min |
| 7 | [Complete Application](./7-Complete-Application) | Full Integration | All | 90 min |
| 8 | [PSRAM Memory](./8-PSRAM-Memory) | External Memory | - | 30 min |
| 9 | [PDM Microphone](./9-PDM-Microphone) | Audio Capture & Streaming | PDM Mic | 35 min |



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



## Recommended Learning Paths

### New to RP2350?
1. [Chapter 0: Getting Started](./0-Getting-Started) - Setup
2. [Chapter 1: Blinking LED](./1-Blinking-LED) - Fastest validation
3. [Chapter 2: ADC Basics](./2-ADC-Basics) - Analog input fundamentals
4. [Chapter 3: WS2812B Implementation](./3-WS2812B-Implementation) - RGB control
5. [Chapter 4: I²C Communication](./4-I2C-Communication) - Scan, BMI270, EEPROM
6. [Chapter 5: SPI MicroSD](./5-SPI-MicroSD) - SPI storage
7. [Chapter 6: HDMI Video](./6-HDMI-Video) - Advanced display output
8. [Chapter 7: Complete Application](./7-Complete-Application) - Full integration
9. [Chapter 8: PSRAM Memory](./8-PSRAM-Memory) - Advanced optimization
10. [Chapter 9: PDM Microphone](./9-PDM-Microphone) - Audio capture

### Intermediate User?
Start with [Chapter 7](./7-Complete-Application) and reference others as needed.

### Have Specific Hardware?
- **Only LED?** -> Chapters 1 + 3
- **Only analog input?** -> Chapter 2
- **Only sensors?** -> Chapter 4
- **Only storage?** -> Chapter 5
- **Only display?** -> Chapter 6
- **Only microphone?** -> Chapter 9
- **Full board validation?** -> Chapter 7
- **Everything?** -> Follow all chapters in order



## Hardware Reference

| Subsystem | GPIO | Protocol | Notes |
|-----------|------|----------|-------|
| Onboard LED | LED_BUILTIN | GPIO | Basic digital output |
| ADC | 26 | Analog | Example ADC input |
| WS2812B | 1 | One-wire | 3 onboard NeoPixels |
| I²C | 8,9 or 24,25 | I²C | Qwiic standard |
| MicroSD | 2,3,4,7 | SPI | SDIO mapped |
| HDMI | 14,18,16,12 | HSTX | 320×240 RGB565 |
| PSRAM | 0 (CS) | SPI | 8 MB external |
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

- **Total chapters**: 9
- **Working examples**: 40+
- **Lines of code**: 2,500+
- **Estimated learning time**: 6-7 hours (all chapters)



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
