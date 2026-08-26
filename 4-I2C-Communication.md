# Chapter 4: I²C Communication

**Objective**: Configure the I²C bus, scan devices, read the internal BMI270, and communicate with external EEPROM.

![EEPROM Pinout](./assets/i2c.png)

## Hardware Configuration

The I²C (Inter-Integrated Circuit) bus uses two wires for data communication.

| Pin | GPIO | Function |
|-----|------|----------|
| SDA (Data) | 8 or 24 | Serial Data Line |
| SCL (Clock) | 9 or 25 | Serial Clock Line |

> Recommended pair for RP2350 examples in this chapter: `SDA=24` and `SCL=25`, because this pins are connected to the QWIIC Connector.

### About Qwiic

Qwiic is a standardized I²C ecosystem that simplifies connections:
- Pre-assembled connectors
- Standard pull-up resistors
- Hot-swappable design

### EEPROM Specifications (24C256 example)

| Parameter | Value |
|-----------|-------|
| Chip Model | 24C256 (example) |
| Capacity | 32 KB |
| I²C Address | 0x50 (standard) |
| Page Size | 32 bytes |
| Write Cycle Time | ~5 ms |



## Step 1: Scan I²C Bus

Find all devices connected to your I²C bus.

### Code

```cpp
#include <Wire.h>

#define SDA_PIN 8
#define SCL_PIN 9

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  // Configure I²C pins
  Wire.setSDA(SDA_PIN);
  Wire.setSCL(SCL_PIN);
  Wire.begin();
  
  Serial.println("Starting I²C scan...\n");
  
  int deviceCount = 0;
  
  // Scan addresses 1 to 127
  for (uint8_t addr = 1; addr < 127; addr++) {
    Wire.beginTransmission(addr);
    byte result = Wire.endTransmission();
    
    if (result == 0) {
      Serial.print("[OK] Device found at 0x");
      Serial.println(addr, HEX);
      deviceCount++;
    }
    
    delay(2);  // Brief pause between scans
  }
  
  Serial.print("\nScan complete. Found ");
  Serial.print(deviceCount);
  Serial.println(" device(s)");
}

void loop() {
  // Nothing to do
}
```

### Testing Steps

1. Upload the code
2. Open Serial Monitor (115200 baud)
3. Note the I²C addresses found
4. Common addresses:
   - **0x50**: EEPROM (24C256)
  - **0x68 / 0x69**: BMI270 IMU
   - **0x68**: RTC (DS3231)
   - **0x38**: IMU (QMC5883L)

### Expected Output

```
Starting I²C scan...

[OK] Device found at 0x50
[OK] Device found at 0x68
Scan complete. Found 2 device(s)
```

---

## Step 2: Read BMI270 Internal IMU

Read the internal BMI270 over I²C.

### Code

```cpp
#include <Wire.h>
#include "SparkFun_BMI270_Arduino_Library.h"

#define SDA_PIN 8
#define SCL_PIN 9
#define PIN_SDO D1
#define PIN_CS D0

// Create a new sensor object
BMI270 imu;

// I2C address selection
uint8_t addr_imu_1 = BMI2_I2C_PRIM_ADDR;  // 0x68
uint8_t addr_imu_2 = BMI2_I2C_SEC_ADDR;   // 0x69

void setup() {
  // Start serial
 // RP2040/RP2350: Esperar a que USB enumere ANTES de tocar I2C
    // Esto evita que I2C bloquee IRQs y mate el CDC
    uint32_t t0 = millis();
    while (!Serial && millis() - t0 < 2000) {
      delay(10);
    }
    delay(200);  // Margen extra de seguridad
    
    Serial.println("\n[RP2040/RP2350] USB CDC listo");

  pinMode(PIN_CS, OUTPUT);
  pinMode(PIN_SDO, OUTPUT);

  digitalWrite(PIN_CS, HIGH);
  digitalWrite(PIN_SDO, HIGH);  // LOW = 0x68 || HIGH = 0x69

  // Initialize the I2C library
  Wire.setSDA(SDA_PIN);
  Wire.setSCL(SCL_PIN);
  Wire.begin();

  bool imu_ok = false;

  Serial.println("Inicializando BMI270...");

  if (imu.beginI2C(addr_imu_1, Wire) == BMI2_OK) {
    Serial.println("BMI270 detectado en 0x68");
    imu_ok = true;
  } else if (imu.beginI2C(addr_imu_2, Wire) == BMI2_OK) {
    Serial.println("BMI270 detectado en 0x69");
    imu_ok = true;
  }

  while (!imu_ok) {
    Serial.println("Error: BMI270 no detectado en 0x68 ni 0x69");
    delay(1000);
  }

  Serial.println("BMI270 connected!");
}

void loop() {
  // Get measurements from the sensor. This must be called before accessing
  // the sensor data, otherwise it will never update
  imu.getSensorData();

  // Print acceleration data
  Serial.print("Acceleration in g's");
  Serial.print("\t");
  Serial.print("X: ");
  Serial.print(imu.data.accelX, 3);
  Serial.print("\t");
  Serial.print("Y: ");
  Serial.print(imu.data.accelY, 3);
  Serial.print("\t");
  Serial.print("Z: ");
  Serial.print(imu.data.accelZ, 3);

  Serial.print("\t");

  // Print rotation data
  Serial.print("Rotation in deg/sec");
  Serial.print("\t");
  Serial.print("X: ");
  Serial.print(imu.data.gyroX, 3);
  Serial.print("\t");
  Serial.print("Y: ");
  Serial.print(imu.data.gyroY, 3);
  Serial.print("\t");
  Serial.print("Z: ");
  Serial.println(imu.data.gyroZ, 3);

  // Print 50x per second
  delay(20);
}
```

### Expected Output

```text
BMI270 Example 1 - Basic Readings I2C
Inicializando BMI270...
BMI270 detectado en 0x68
BMI270 connected!
Acceleration in g's	X: 0.012	Y: -0.006	Z: 1.001	Rotation in deg/sec	X: 0.021	Y: -0.030	Z: 0.004
```
## Expected Result
<div align="center">
  <img src="./assets/bmi270.png" alt="Internal BMI270 Reading" width="600">
  <br>
  <em>Running bmi270 example</em>
</div>

> **Note:** The board shown in the GIF may differ from the current production version.

---

## Step 3: Read/Write Single Byte from EEPROM

Perform basic EEPROM operations.

### Code

```cpp
#include <Wire.h>

#define SDA_PIN 24
#define SCL_PIN 25
#define EEPROM_ADDR 0x50

// Read single byte from EEPROM
uint8_t eepromReadByte(uint16_t memAddr) {
  Wire.beginTransmission(EEPROM_ADDR);
  Wire.write(memAddr >> 8);     // MSB (high byte)
  Wire.write(memAddr & 0xFF);   // LSB (low byte)
  Wire.endTransmission(false);  // Don't release bus
  
  Wire.requestFrom(EEPROM_ADDR, 1);  // Request 1 byte
  
  if (Wire.available()) {
    return Wire.read();
  }
  
  return 0xFF;  // Return 0xFF if read fails
}

// Write single byte to EEPROM
void eepromWriteByte(uint16_t memAddr, uint8_t data) {
  Wire.beginTransmission(EEPROM_ADDR);
  Wire.write(memAddr >> 8);     // Address MSB
  Wire.write(memAddr & 0xFF);   // Address LSB
  Wire.write(data);              // Data byte
  Wire.endTransmission();        // Release bus
  
  delay(5);  // EEPROM write cycle time
}

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  Wire.setSDA(SDA_PIN);
  Wire.setSCL(SCL_PIN);
  Wire.begin();
  
  Serial.println("EEPROM Single Byte Test\n");
  
  // Write byte to address 0x0000
  Serial.println("Writing 0xAB to address 0x0000...");
  eepromWriteByte(0x0000, 0xAB);
  delay(10);
  
  // Read it back
  Serial.println("Reading from address 0x0000...");
  uint8_t value = eepromReadByte(0x0000);
  
  Serial.print("Read value: 0x");
  Serial.println(value, HEX);
  
  if (value == 0xAB) {
    Serial.println("[OK] Write/read successful!");
  } else {
    Serial.println("[ERROR] Mismatch!");
  }
}

void loop() {
  // Nothing to do
}
```

### Expected Output

```
EEPROM Single Byte Test

Writing 0xAB to address 0x0000...
Reading from address 0x0000...
Read value: 0xab
[OK] Write/read successful!
```

---

## Step 4: Read/Write Multiple Bytes

Work with larger data blocks.

### Code

```cpp
#include <Wire.h>

#define SDA_PIN 24
#define SCL_PIN 25
#define EEPROM_ADDR 0x50

// Read multiple consecutive bytes
void eepromReadSeq(uint16_t memAddr, uint8_t *buf, size_t len) {
  Wire.beginTransmission(EEPROM_ADDR);
  Wire.write(memAddr >> 8);
  Wire.write(memAddr & 0xFF);
  Wire.endTransmission(false);
  
  size_t received = 0;
  
  while (received < len) {
    // Request max 32 bytes per transmission
    size_t request = (len - received > 32) ? 32 : (len - received);
    
    Wire.requestFrom(EEPROM_ADDR, (int)request);
    
    while (Wire.available() && received < len) {
      buf[received++] = Wire.read();
    }
  }
}

// Write multiple consecutive bytes (page-aligned)
void eepromWriteSeq(uint16_t memAddr, const uint8_t *data, size_t len) {
  const size_t pageSize = 32;  // 24C256 page size
  size_t offset = 0;
  
  while (offset < len) {
    // Calculate space in current page
    size_t pageSpace = pageSize - ((memAddr + offset) % pageSize);
    size_t chunk = (len - offset < pageSpace) ? (len - offset) : pageSpace;
    
    // Write chunk
    Wire.beginTransmission(EEPROM_ADDR);
    Wire.write((memAddr + offset) >> 8);
    Wire.write((memAddr + offset) & 0xFF);
    Wire.write(data + offset, chunk);
    Wire.endTransmission();
    
    delay(5);  // Write cycle time
    offset += chunk;
  }
}

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  Wire.setSDA(SDA_PIN);
  Wire.setSCL(SCL_PIN);
  Wire.begin();
  
  Serial.println("EEPROM Sequential Test\n");
  
  // Test string
  const char *testString = "Hello RP2350!";
  size_t len = strlen(testString) + 1;  // Include null terminator
  
  // Write
  Serial.println("Writing string to address 0x0100...");
  eepromWriteSeq(0x0100, (const uint8_t *)testString, len);
  delay(20);
  
  // Read back
  Serial.println("Reading string back...");
  uint8_t readBuf[64];
  eepromReadSeq(0x0100, readBuf, len);
  
  Serial.print("Read: ");
  Serial.println((char *)readBuf);
  
  if (strcmp((char *)readBuf, testString) == 0) {
    Serial.println("[OK] Data matches!");
  } else {
    Serial.println("[ERROR] Data mismatch!");
  }
}

void loop() {
  // Nothing to do
}
```

### Testing Steps

1. Upload the code
2. Verify the string is written and read back correctly
3. Check Serial Monitor for confirmation

---

## Step 5: Hexadecimal Dump

Display EEPROM contents in hex format for debugging.

### Code

```cpp
#include <Wire.h>

#define SDA_PIN 24
#define SCL_PIN 25
#define EEPROM_ADDR 0x50

void eepromReadSeq(uint16_t memAddr, uint8_t *buf, size_t len) {
  Wire.beginTransmission(EEPROM_ADDR);
  Wire.write(memAddr >> 8);
  Wire.write(memAddr & 0xFF);
  Wire.endTransmission(false);
  
  size_t received = 0;
  while (received < len) {
    size_t request = (len - received > 32) ? 32 : (len - received);
    Wire.requestFrom(EEPROM_ADDR, (int)request);
    while (Wire.available() && received < len) {
      buf[received++] = Wire.read();
    }
  }
}

// Print EEPROM contents as hex dump
void dumpEEPROM(uint16_t startAddr, size_t len) {
  uint8_t buf[16];
  
  for (size_t i = 0; i < len; i += 16) {
    size_t chunk = (len - i > 16) ? 16 : (len - i);
    eepromReadSeq(startAddr + i, buf, chunk);
    
    // Print address
    Serial.printf("%04X: ", startAddr + i);
    
    // Print hex values
    for (size_t j = 0; j < chunk; j++) {
      Serial.printf("%02X ", buf[j]);
    }
    
    // Print ASCII representation
    Serial.print("  |");
    for (size_t j = 0; j < chunk; j++) {
      if (buf[j] >= 32 && buf[j] < 127) {
        Serial.write(buf[j]);
      } else {
        Serial.write('.');
      }
    }
    Serial.println("|");
  }
}

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  Wire.setSDA(SDA_PIN);
  Wire.setSCL(SCL_PIN);
  Wire.begin();
  
  Serial.println("EEPROM Hex Dump (0x0000 - 0x0100)\n");
  dumpEEPROM(0x0000, 256);
}

void loop() {
  // Nothing to do
}
```

### Expected Output

```
EEPROM Hex Dump (0x0000 - 0x0100)

0000: 48 65 6C 6C 6F 20 52 50 32 33 35 30 21 00 FF FF  |Hello RP2350!.  |
0010: FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF  |................|
0020: FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF  |................|
...
```

---

## Step 6: EEPROM Data Structure Storage

Store complex data structures in EEPROM.

### Code

```cpp
#include <Wire.h>

#define SDA_PIN 24
#define SCL_PIN 25
#define EEPROM_ADDR 0x50

// Simple data structure to store
struct SensorConfig {
  uint16_t sampleRate;    // Samples per second
  uint8_t  gainLevel;     // 0-15
  uint32_t calibration;   // Calibration value
  char     label[16];     // Name
};

void eepromReadSeq(uint16_t memAddr, uint8_t *buf, size_t len) {
  // [Same as before]
  Wire.beginTransmission(EEPROM_ADDR);
  Wire.write(memAddr >> 8);
  Wire.write(memAddr & 0xFF);
  Wire.endTransmission(false);
  
  size_t received = 0;
  while (received < len) {
    size_t request = (len - received > 32) ? 32 : (len - received);
    Wire.requestFrom(EEPROM_ADDR, (int)request);
    while (Wire.available() && received < len) {
      buf[received++] = Wire.read();
    }
  }
}

void eepromWriteSeq(uint16_t memAddr, const uint8_t *data, size_t len) {
  // [Same as before]
  const size_t pageSize = 32;
  size_t offset = 0;
  
  while (offset < len) {
    size_t pageSpace = pageSize - ((memAddr + offset) % pageSize);
    size_t chunk = (len - offset < pageSpace) ? (len - offset) : pageSpace;
    
    Wire.beginTransmission(EEPROM_ADDR);
    Wire.write((memAddr + offset) >> 8);
    Wire.write((memAddr + offset) & 0xFF);
    Wire.write(data + offset, chunk);
    Wire.endTransmission();
    
    delay(5);
    offset += chunk;
  }
}

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  Wire.setSDA(SDA_PIN);
  Wire.setSCL(SCL_PIN);
  Wire.begin();
  
  // Create config
  SensorConfig config;
  config.sampleRate = 1000;
  config.gainLevel = 8;
  config.calibration = 0x12345678;
  strcpy(config.label, "Sensor-01");
  
  Serial.println("Saving sensor config to EEPROM...");
  
  // Write to EEPROM at address 0x0200
  eepromWriteSeq(0x0200, (uint8_t *)&config, sizeof(config));
  delay(20);
  
  // Read back
  SensorConfig readConfig;
  eepromReadSeq(0x0200, (uint8_t *)&readConfig, sizeof(readConfig));
  
  Serial.println("\nRead configuration:");
  Serial.print("Sample Rate: ");
  Serial.println(readConfig.sampleRate);
  
  Serial.print("Gain Level: ");
  Serial.println(readConfig.gainLevel);
  
  Serial.print("Calibration: 0x");
  Serial.println(readConfig.calibration, HEX);
  
  Serial.print("Label: ");
  Serial.println(readConfig.label);
  
  if (readConfig.sampleRate == config.sampleRate) {
    Serial.println("\n[OK] Configuration saved and restored successfully!");
  } else {
    Serial.println("\n[ERROR] Configuration mismatch!");
  }
}

void loop() {
  // Nothing to do
}
```

---

## Step 7: Multiple I²C Devices

Work with multiple devices on the same bus.

### Code

```cpp
#include <Wire.h>

#define SDA_PIN 24
#define SCL_PIN 25

#define EEPROM_ADDR   0x50  // EEPROM
#define RTC_ADDR      0x68  // Real-time clock (example)
#define SENSOR_ADDR   0x38  // Sensor (example)

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  Wire.setSDA(SDA_PIN);
  Wire.setSCL(SCL_PIN);
  Wire.begin();
  
  Serial.println("Checking I²C devices:\n");
  
  // Check EEPROM
  Wire.beginTransmission(EEPROM_ADDR);
  if (Wire.endTransmission() == 0) {
    Serial.println("[OK] EEPROM (0x50) - Found");
  } else {
    Serial.println("[ERROR] EEPROM (0x50) - Not found");
  }
  
  // Check RTC
  Wire.beginTransmission(RTC_ADDR);
  if (Wire.endTransmission() == 0) {
    Serial.println("[OK] RTC (0x68) - Found");
  } else {
    Serial.println("[ERROR] RTC (0x68) - Not found");
  }
  
  // Check Sensor
  Wire.beginTransmission(SENSOR_ADDR);
  if (Wire.endTransmission() == 0) {
    Serial.println("[OK] Sensor (0x38) - Found");
  } else {
    Serial.println("[ERROR] Sensor (0x38) - Not found");
  }
}

void loop() {
  // Nothing to do
}
```

---

## Timing Considerations

### I²C Clock Speeds

| Speed | Max Distance | Use Case |
|-------|--------------|----------|
| 100 kHz (Standard) | ~1 meter | General purpose, long wires |
| 400 kHz (Fast) | ~30 cm | Most sensors and devices |
| 1 MHz (Fast+) | ~10 cm | Short-distance, high-speed |

### EEPROM Write Timing

```cpp
// Write timing for 24C256:
// - Write operation takes ~5ms
// - Must wait before next write
// - Multiple page writes: 5ms × number of pages

void fastMultipleWrite(const uint8_t *data, size_t len) {
  // [ERROR] Too fast - causes write collision
  for (int i = 0; i < len; i++) {
    eepromWriteByte(i, data[i]);
  }
}

void correctWrite(const uint8_t *data, size_t len) {
  // [OK] Correct - respects write timing
  for (int i = 0; i < len; i++) {
    eepromWriteByte(i, data[i]);
    delay(10);  // Wait 10ms between writes
  }
}
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| I²C scan finds no devices | Check SDA/SCL wiring and pull-up resistors |
| Write fails silently | Verify EEPROM address and page alignment |
| Data corruption | Check wiring, add capacitors near power |
| Slow communication | Try reducing I²C speed or checking for interference |

---

## Next Steps

[OK] **Completed**: I²C scan, BMI270, and EEPROM validation  
Next: [Chapter 5: SPI MicroSD](./5-SPI-MicroSD)
