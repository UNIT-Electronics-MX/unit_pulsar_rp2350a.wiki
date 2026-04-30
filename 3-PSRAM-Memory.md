# Chapter 3: External PSRAM Memory

**Objective**: Extend available memory with an 8MB external PSRAM chip for large buffers and data structures.

![PSRAM Chip](./assets/psram.png)
## Hardware Configuration

The PSRAM (Pseudo-Static RAM) chip APS6404L-3SQR-ZR connects via SPI.

| Parameter | Value |
|-----------|-------|
| Chip Model | APS6404L-3SQR-ZR |
| Capacity | 8 MB (8,388,608 bytes) |
| Interface | SPI |
| Chip Select (CS) | GPIO 0 |
| Base Address | 0x11000000 |
| Speed | Configurable (typically 133 MHz) |

### Critical Arduino IDE Setup

** This step is mandatory before using PSRAM:**

1. Open **Arduino IDE**
2. Go to **Tools** menu
3. Find **PSRAM CS** option
4. Select **GPIO 0**

Without this configuration, the `RP2350_PSRAM_CS` symbol will not be defined and PSRAM will be inaccessible.



## Step 1: Detect PSRAM

Check if PSRAM is available and get its size.

### Code

```cpp
void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  Serial.println("Checking PSRAM...");
  
  // Check if PSRAM is configured
  #if defined(RP2350_PSRAM_CS)
    Serial.print("[OK] PSRAM CS configured on GPIO ");
    Serial.println(RP2350_PSRAM_CS);
  #else
    Serial.println("[ERROR] ERROR: PSRAM CS not defined!");
    Serial.println("   Fix: Tools > PSRAM CS > GPIO 0");
    while(1);  // Halt
  #endif
  
  // Get PSRAM size
  uint32_t psramSize = rp2040.getPSRAMSize();
  
  if (psramSize == 0) {
    Serial.println("[ERROR] ERROR: No PSRAM detected");
    Serial.println("   - Check chip wiring");
    Serial.println("   - Verify chip is powered");
    while(1);
  }
  
  Serial.print("[OK] PSRAM detected: ");
  Serial.print(psramSize / (1024*1024));
  Serial.println(" MB");
  
  // Get free PSRAM
  uint32_t freePsram = rp2040.getFreePSRAMHeap();
  Serial.print("[OK] Free PSRAM: ");
  Serial.print(freePsram / 1024);
  Serial.println(" KB");
}

void loop() {
  // Nothing to do
}
```

### Expected Output

```
Checking PSRAM...
[OK] PSRAM CS configured on GPIO 0
[OK] PSRAM detected: 8 MB
[OK] Free PSRAM: 8192 KB
```

### Troubleshooting

| Problem | Solution |
|---------|----------|
| "PSRAM CS not defined" | Go to Tools > PSRAM CS > GPIO 0, then reload |
| "No PSRAM detected" | Check chip wiring and power connectors |


## Step 2: Static Variables in PSRAM

Reserve variables in PSRAM instead of consuming SRAM.

### Code

```cpp
// ========== PSRAM LOCATION ==========
// These variables live in external PSRAM, not internal SRAM

#if defined(RP2350_PSRAM_CS)
  // 1MB buffer for large data
  uint8_t bigBuffer[1024*1024] PSRAM;
  
  // Array of 10,000 integers (40 KB)
  int dataArray[10000] PSRAM;
  
  // String buffer (64 KB)
  char textBuffer[64*1024] PSRAM;
#else
  #error "PSRAM not configured. Set Tools > PSRAM CS > GPIO 0"
#endif

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  Serial.println("Testing PSRAM variables...");
  
  // Initialize buffer with pattern
  for (int i = 0; i < 1024*10; i++) {
    bigBuffer[i] = (i & 0xFF);
  }
  
  Serial.println("[OK] Writing to bigBuffer");
  
  // Initialize array
  for (int i = 0; i < 10000; i++) {
    dataArray[i] = i * 2;
  }
  
  Serial.println("[OK] Writing to dataArray");
  
  // Display sizes
  Serial.print("bigBuffer size: ");
  Serial.print(sizeof(bigBuffer) / 1024);
  Serial.println(" KB (in PSRAM)");
  
  Serial.print("dataArray size: ");
  Serial.print(sizeof(dataArray) / 1024);
  Serial.println(" KB (in PSRAM)");
  
  Serial.print("RAM saved: ");
  Serial.print((sizeof(bigBuffer) + sizeof(dataArray)) / 1024);
  Serial.println(" KB");
}

void loop() {
  // Demonstrate reading from PSRAM
  static unsigned long lastCheck = 0;
  
  if (millis() - lastCheck > 5000) {
    // Verify data integrity
    bool valid = true;
    for (int i = 0; i < 10000; i++) {
      if (dataArray[i] != i * 2) {
        valid = false;
        break;
      }
    }
    
    if (valid) {
      Serial.println("[OK] PSRAM data verified");
    } else {
      Serial.println("[ERROR] PSRAM data corrupted!");
    }
    
    lastCheck = millis();
  }
}
```

### Memory Impact

Without `PSRAM` attribute, variables consume **internal SRAM** (limited):
```cpp
uint8_t bigBuffer[1024*1024];  // Uses 1MB of 520KB total SRAM -> CRASH!
```

With `PSRAM` attribute, variables use **external memory** (abundant):
```cpp
uint8_t bigBuffer[1024*1024] PSRAM;  // Uses 1MB of 8MB external PSRAM -> OK
```

---

## Step 3: Dynamic Memory Allocation

Allocate memory at runtime from PSRAM.

### Code

```cpp
void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  Serial.println("Dynamic PSRAM allocation test...");
  
  // Allocate 2 MB from PSRAM
  size_t allocSize = 2 * 1024 * 1024;  // 2 MB
  
  void *ptr = pmalloc(allocSize);
  
  if (ptr == NULL) {
    Serial.println("[ERROR] PSRAM allocation failed");
    return;
  }
  
  Serial.print("[OK] Allocated ");
  Serial.print(allocSize / (1024*1024));
  Serial.println(" MB from PSRAM");
  
  // Write pattern to allocated memory
  Serial.println("Writing pattern...");
  uint8_t *buffer = (uint8_t *)ptr;
  for (size_t i = 0; i < 1024*100; i++) {
    buffer[i] = i & 0xFF;
  }
  
  Serial.println("[OK] Pattern written");
  
  // Verify pattern
  Serial.println("Verifying pattern...");
  bool valid = true;
  for (size_t i = 0; i < 1024*100; i++) {
    if (buffer[i] != (i & 0xFF)) {
      valid = false;
      break;
    }
  }
  
  if (valid) {
    Serial.println("[OK] Pattern verified");
  } else {
    Serial.println("[ERROR] Pattern verification failed");
  }
  
  // Free memory
  pfree(ptr);
  Serial.println("[OK] Memory freed");
}

void loop() {
  // Nothing to do
}
```

### Dynamic Allocation Functions

| Function | Purpose |
|----------|---------|
| `pmalloc(size)` | Allocate `size` bytes from PSRAM heap |
| `pfree(ptr)` | Free memory pointed to by `ptr` |
| `prealloc(ptr, size)` | Resize allocated memory |

---

## Step 4: Memory Testing

Validate PSRAM read/write reliability.

### Code

```cpp
#define TEST_SIZE (6 * 1024 * 1024)  // Test 6 MB
uint8_t testData[TEST_SIZE] PSRAM;

void testPSRAM() {
  Serial.println("\n========== PSRAM Test Start ==========");
  
  // === WRITE TEST ===
  Serial.println("Writing 6MB pattern...");
  unsigned long writeStart = millis();
  
  for (uint32_t i = 0; i < TEST_SIZE; i += 100000) {
    for (uint32_t j = i; j < i + 100000 && j < TEST_SIZE; j++) {
      testData[j] = (j & 0xFF);
    }
    if (i % 1000000 == 0) Serial.print(".");
  }
  
  unsigned long writeTime = millis() - writeStart;
  Serial.print("\n[OK] Write completed in ");
  Serial.print(writeTime);
  Serial.println(" ms");
  
  // === READ & VERIFY TEST ===
  Serial.println("Verifying 6MB pattern...");
  unsigned long readStart = millis();
  
  uint32_t errorCount = 0;
  for (uint32_t i = 0; i < TEST_SIZE; i += 100000) {
    for (uint32_t j = i; j < i + 100000 && j < TEST_SIZE; j++) {
      if (testData[j] != (j & 0xFF)) {
        errorCount++;
        if (errorCount <= 10) {  // Print first 10 errors
          Serial.print("Error at offset 0x");
          Serial.println(j, HEX);
        }
      }
    }
    if (i % 1000000 == 0) Serial.print(".");
  }
  
  unsigned long readTime = millis() - readStart;
  Serial.print("\n[OK] Verification completed in ");
  Serial.print(readTime);
  Serial.println(" ms");
  
  if (errorCount == 0) {
    Serial.println("[OK] All data verified correctly!");
  } else {
    Serial.print("[ERROR] Found ");
    Serial.print(errorCount);
    Serial.println(" errors");
  }
  
  // === PERFORMANCE STATS ===
  Serial.println("\n--- Performance Stats ---");
  Serial.print("Write bandwidth: ");
  Serial.print((TEST_SIZE / 1024) / (float)writeTime);
  Serial.println(" KB/ms");
  
  Serial.print("Read bandwidth: ");
  Serial.print((TEST_SIZE / 1024) / (float)readTime);
  Serial.println(" KB/ms");
  
  Serial.println("========== PSRAM Test End ==========\n");
}

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  #if defined(RP2350_PSRAM_CS)
    if (rp2040.getPSRAMSize() > 0) {
      testPSRAM();
    } else {
      Serial.println("[ERROR] PSRAM not detected");
    }
  #else
    Serial.println("[ERROR] PSRAM not configured");
  #endif
}

void loop() {
  delay(1000);
}
```

### Expected Output

```
========== PSRAM Test Start ==========
Writing 6MB pattern...
......................
[OK] Write completed in 2847 ms
Verifying 6MB pattern...
......................
[OK] Verification completed in 2156 ms
--- Performance Stats ---
Write bandwidth: 2.23 KB/ms
Read bandwidth: 2.95 KB/ms
[OK] All data verified correctly!
========== PSRAM Test End ==========
```

---

## Step 5: Memory Monitoring

Track PSRAM and SRAM usage in real-time.

### Code

```cpp
void printMemoryStatus() {
  Serial.println("\n========== Memory Status ==========");
  
  // Internal SRAM
  uint32_t totalHeap = rp2040.getTotalHeap();
  uint32_t freeHeap = rp2040.getFreeHeap();
  uint32_t usedHeap = totalHeap - freeHeap;
  
  Serial.print("Internal SRAM Total: ");
  Serial.print(totalHeap / 1024);
  Serial.println(" KB");
  
  Serial.print("Internal SRAM Used: ");
  Serial.print(usedHeap / 1024);
  Serial.print(" KB (");
  Serial.print((usedHeap * 100) / totalHeap);
  Serial.println("%)");
  
  Serial.print("Internal SRAM Free: ");
  Serial.print(freeHeap / 1024);
  Serial.println(" KB");
  
  #if defined(RP2350_PSRAM_CS)
    // External PSRAM
    uint32_t psramSize = rp2040.getPSRAMSize();
    uint32_t freePsram = rp2040.getFreePSRAMHeap();
    uint32_t usedPsram = psramSize - freePsram;
    
    Serial.print("\nExternal PSRAM Total: ");
    Serial.print(psramSize / (1024*1024));
    Serial.println(" MB");
    
    Serial.print("External PSRAM Used: ");
    Serial.print(usedPsram / 1024);
    Serial.print(" KB (");
    Serial.print((usedPsram * 100) / psramSize);
    Serial.println("%)");
    
    Serial.print("External PSRAM Free: ");
    Serial.print(freePsram / 1024);
    Serial.println(" KB");
  #endif
  
  Serial.println("====================================\n");
}

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);
  
  printMemoryStatus();
}

void loop() {
  // Print every 5 seconds
  static unsigned long lastPrint = 0;
  
  if (millis() - lastPrint > 5000) {
    printMemoryStatus();
    lastPrint = millis();
  }
  
  delay(1000);
}
```

### Expected Output

```
========== Memory Status ==========
Internal SRAM Total: 520 KB
Internal SRAM Used: 245 KB (47%)
Internal SRAM Free: 275 KB

External PSRAM Total: 8 MB
External PSRAM Used: 1024 KB (12%)
External PSRAM Free: 7168 KB
====================================
```

---

## Important Considerations

### 1. PSRAM Speed vs SRAM

PSRAM is **slower** than internal SRAM but has **much more capacity**. Use it for:

```cpp
// [OK] Good use cases for PSRAM:
uint8_t largeBuffer[512*1024] PSRAM;      // Large buffers
uint16_t framebuffer[76800] PSRAM;        // Video framebuffer
float sensorLog[100000] PSRAM;            // Data logging

// [ERROR] Not good for PSRAM:
uint8_t fastCounter PSRAM;                // Better in SRAM (accessed frequently)
int volatile flag PSRAM;                  // Volatile vars should be in SRAM
```

### 2. Latency Considerations

Each PSRAM access might have variable latency. For real-time applications:

```cpp
// [ERROR] This might miss timing:
while (millis() - start < 1) {  // Tight 1ms loop
  value = psramBuffer[index++];  // Variable latency
}

// [OK] Better: Copy to SRAM first for tight loops
uint8_t tmpBuffer[256];
memcpy(tmpBuffer, &psramBuffer[index], 256);
for (int i = 0; i < 256; i++) {
  value = tmpBuffer[i];
}
```

### 3. Power Considerations

PSRAM consumes additional power. In battery-powered applications:

```cpp
// Disable PSRAM when not needed
#ifdef PSRAM_ENABLED
  // Use PSRAM
#else
  // Use SRAM only for low-power mode
#endif
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| PSRAM allocation fails | Reduce allocation size, check available memory |
| Data corruption | Verify chip wiring and power supply |
| Slow access | PSRAM is slower than SRAM; acceptable for bulk storage |
| CS pin conflicts | Change PSRAM CS in Tools menu and verify no other use |

---

## Next Steps

[OK] **Completed**: External PSRAM memory validation  
➜ **Next**: [Chapter 4: I²C Communication & EEPROM](./chapter-04-i2c-eeprom.md)
