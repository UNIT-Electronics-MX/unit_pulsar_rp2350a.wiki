# Chapter 1: MicroSD Storage Subsystem

**Objective**: Validate MicroSD card read/write operations using SDIO protocol mapped over SPI.

## Hardware Configuration

![MicroSD Pinout](./assets/sdcard.png)

The MicroSD interface uses SDIO protocol on standard SPI pins.

| Signal | GPIO | SDIO Function |
|--------|------|---------------|
| MOSI   | 3    | SDIO_CMD      |
| MISO   | 4    | SDIO_DAT0     |
| SCK    | 2    | SDIO_CLK      |
| CS     | 7    | SDIO_DAT3     |

### Prerequisites

- **MicroSD Card**: Must be formatted as FAT32
- **Library**: SDFS (native RP2040/RP2350 core)
-  **Important**: Avoid SdFat-Adafruit Fork to prevent symbol conflicts

## Step 1: Basic Initialization Test

This example initializes the SD card and checks if it's working.

### Code

```cpp
#include <SPI.h>
#include <SDFS.h>

#define MOSI_PIN 3
#define MISO_PIN 4
#define SCK_PIN  2
#define CS_PIN   7

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);  // Wait for serial monitor
  
  Serial.println("Initializing SD card...");
  
  // Configure SPI pins for RP2350
  SPI.setRX(MISO_PIN);
  SPI.setTX(MOSI_PIN);
  SPI.setSCK(SCK_PIN);
  SPI.begin();
  
  // Configure SDFS
  SDFSConfig cfg;
  cfg.setCSPin(CS_PIN);
  cfg.setSPI(SPI);
  
  if (!SDFS.setConfig(cfg)) {
    Serial.println("[ERROR] ERROR: Failed to set SDFS config");
    return;
  }
  
  if (!SDFS.begin()) {
    Serial.println("[ERROR] ERROR: SD card not initialized");
    Serial.println("   - Check FAT32 format");
    Serial.println("   - Verify GPIO wiring");
    return;
  }
  
  Serial.println("[OK] SD card initialized successfully");
  
  // Get SD card size
  uint64_t cardSize = SDFS.totalBytes();
  uint64_t usedSize = SDFS.usedBytes();
  
  Serial.print("Card Size: ");
  Serial.print(cardSize / (1024*1024));
  Serial.println(" MB");
  Serial.print("Used Space: ");
  Serial.print(usedSize / (1024*1024));
  Serial.println(" MB");
}

void loop() {
  // Nothing to do in loop for initialization test
}
```

### Testing Steps

1. Open **Serial Monitor** (115200 baud)
2. Upload the code
3. Verify you see `[OK] SD card initialized successfully`
4. Check the card size output

### Expected Output

```
Initializing SD card...
[OK] SD card initialized successfully
Card Size: 16 MB
Used Space: 0 MB
```

---

## Step 2: File Write and Read Operations

This example writes text to a file and reads it back.

### Code

```cpp
#include <SPI.h>
#include <SDFS.h>

#define MOSI_PIN 3
#define MISO_PIN 4
#define SCK_PIN  2
#define CS_PIN   7

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  // Initialize SD card (same as before)
  SPI.setRX(MISO_PIN);
  SPI.setTX(MOSI_PIN);
  SPI.setSCK(SCK_PIN);
  SPI.begin();
  
  SDFSConfig cfg;
  cfg.setCSPin(CS_PIN);
  cfg.setSPI(SPI);
  
  if (!SDFS.setConfig(cfg) || !SDFS.begin()) {
    Serial.println("[ERROR] SD initialization failed");
    return;
  }
  
  Serial.println("[OK] SD card ready");
  
  // === WRITE OPERATION ===
  Serial.println("\nWriting to file...");
  File myFile = SDFS.open("/test.txt", "w");
  
  if (!myFile) {
    Serial.println("[ERROR] ERROR: Could not create file");
    return;
  }
  
  // Write test data
  myFile.println("RP2350 Test Line 1");
  myFile.println("RP2350 Test Line 2");
  myFile.println("Timestamp: " + String(millis()));
  
  // CRITICAL: Call flush() to ensure data integrity
  if (!myFile.flush()) {
    Serial.println("[ERROR] ERROR: Flush failed");
  }
  
  myFile.close();
  Serial.println("[OK] File written successfully");
  
  // === READ OPERATION ===
  Serial.println("\nReading from file...");
  myFile = SDFS.open("/test.txt", "r");
  
  if (!myFile) {
    Serial.println("[ERROR] ERROR: Could not open file");
    return;
  }
  
  Serial.println("Content:");
  while (myFile.available()) {
    Serial.write(myFile.read());
  }
  
  myFile.close();
  Serial.println("\n[OK] File read successfully");
}

void loop() {
  // Nothing to do
}
```

### Testing Steps

1. Upload and open Serial Monitor
2. Verify write operation succeeds
3. Check that file content is read back correctly
4. Using file manager, verify `/test.txt` exists on your SD card

### Expected Output

```
[OK] SD card ready

Writing to file...
[OK] File written successfully

Reading from file...
Content:
RP2350 Test Line 1
RP2350 Test Line 2
Timestamp: 152
[OK] File read successfully
```

---

## Step 3: Directory Listing

This example shows how to list all files in a directory.

### Code

```cpp
#include <SPI.h>
#include <SDFS.h>

#define MOSI_PIN 3
#define MISO_PIN 4
#define SCK_PIN  2
#define CS_PIN   7

// Function to recursively list files
void listFiles(const char *dirname, uint8_t levels) {
  File root = SDFS.open(dirname);
  
  if (!root || !root.isDirectory()) {
    Serial.println("Error: Could not open directory");
    return;
  }
  
  File file = root.openNextFile();
  
  while (file) {
    // Print indentation based on directory depth
    for (uint8_t i = 0; i < levels; i++) {
      Serial.print("  ");
    }
    
    if (file.isDirectory()) {
      Serial.print("[DIR]  ");
      Serial.println(file.name());
      
      // Recurse into subdirectories
      if (levels < 3) {  // Limit recursion depth
        listFiles(file.name(), levels + 1);
      }
    } else {
      Serial.print("[FILE] ");
      Serial.print(file.name());
      Serial.print(" (");
      Serial.print(file.size());
      Serial.println(" bytes)");
    }
    
    file = root.openNextFile();
  }
  
  root.close();
}

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  // Initialize SD card
  SPI.setRX(MISO_PIN);
  SPI.setTX(MOSI_PIN);
  SPI.setSCK(SCK_PIN);
  SPI.begin();
  
  SDFSConfig cfg;
  cfg.setCSPin(CS_PIN);
  cfg.setSPI(SPI);
  
  if (!SDFS.setConfig(cfg) || !SDFS.begin()) {
    Serial.println("[ERROR] SD initialization failed");
    return;
  }
  
  Serial.println("📁 Directory Listing:\n");
  listFiles("/", 0);
}

void loop() {
  // Nothing to do
}
```

### Expected Output

```
📁 Directory Listing:

[DIR]  DATA
[FILE] test.txt (56 bytes)
[FILE] config.ini (128 bytes)
  [FILE] log001.csv (2048 bytes)
  [FILE] log002.csv (1856 bytes)
```

---

## Step 4: Data Logging Example

Practical example: Log sensor data or timestamps at regular intervals.

### Code

```cpp
#include <SPI.h>
#include <SDFS.h>

#define MOSI_PIN 3
#define MISO_PIN 4
#define SCK_PIN  2
#define CS_PIN   7

unsigned long lastLogTime = 0;
const unsigned long LOG_INTERVAL = 5000;  // Log every 5 seconds
uint32_t logCounter = 0;

void logData() {
  // Open file in append mode
  File logFile = SDFS.open("/data_log.csv", "a");
  
  if (!logFile) {
    Serial.println("[ERROR] Could not open log file");
    return;
  }
  
  // Write timestamp and counter
  logFile.print(millis());
  logFile.print(",");
  logFile.print(logCounter++);
  logFile.print(",");
  logFile.println(analogRead(A0));  // Example: read analog value
  
  logFile.flush();
  logFile.close();
  
  Serial.print("[OK] Data logged (");
  Serial.print(logCounter);
  Serial.println(" entries)");
}

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  // Initialize SD card
  SPI.setRX(MISO_PIN);
  SPI.setTX(MOSI_PIN);
  SPI.setSCK(SCK_PIN);
  SPI.begin();
  
  SDFSConfig cfg;
  cfg.setCSPin(CS_PIN);
  cfg.setSPI(SPI);
  
  if (!SDFS.setConfig(cfg) || !SDFS.begin()) {
    Serial.println("[ERROR] SD initialization failed");
    return;
  }
  
  // Optional: Clear previous log
  // SDFS.remove("/data_log.csv");
  
  Serial.println("Data logging enabled");
  Serial.println("Logging every " + String(LOG_INTERVAL) + "ms");
}

void loop() {
  if (millis() - lastLogTime >= LOG_INTERVAL) {
    logData();
    lastLogTime = millis();
  }
  
  delay(100);
}
```

### Testing Steps

1. Upload the code
2. Let it run for 30+ seconds
3. Remove the SD card (safely)
4. Read `data_log.csv` on your computer
5. Verify it contains logged entries with timestamps

---

## Technical Considerations

### Memory Usage per File Descriptor

Each open file consumes **2-4 KB** of SRAM. Be careful when opening multiple files simultaneously.

```cpp
// [ERROR] BAD: Wastes memory
File f1 = SDFS.open("/file1.txt", "r");
File f2 = SDFS.open("/file2.txt", "r");
File f3 = SDFS.open("/file3.txt", "r");
// 6-12 KB consumed!

// [OK] GOOD: Open one at a time
File f1 = SDFS.open("/file1.txt", "r");
// ... use f1 ...
f1.close();
File f2 = SDFS.open("/file2.txt", "r");
// ... use f2 ...
f2.close();
```

### Critical: Always Call flush()

After writing data, **always call `flush()`** to guarantee data integrity:

```cpp
File f = SDFS.open("/data.txt", "w");
f.println("Important data");
f.flush();  // Don't skip this!
f.close();
```

### SD Card Formatting

Your card **must be FAT32 formatted**. Other formats like exFAT or NTFS are not supported.

To format on Windows:
1. Right-click SD card -> Format
2. File System: **FAT32**
3. Allocation Unit Size: Default

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "SD initialization failed" | Check GPIO wiring, ensure card is FAT32 formatted |
| "Could not create file" | Verify card has free space, check write permissions |
| File appears empty | Make sure to call `flush()` before `close()` |
| Slow write speed | Reduce SPI frequency if too high for your card |
| Files corrupt after power cut | Always use `flush()` after critical writes |

---

## Next Steps

[OK] **Completed**: MicroSD subsystem validation  
➜ **Next**: [Chapter 2: HDMI/DVI Video Output](./chapter-02-hdmi-video.md)
