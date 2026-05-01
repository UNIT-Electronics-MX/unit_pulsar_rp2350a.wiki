# Chapter 6: PDM Microphone

![Microphone Pinout](./assets/pdm.png)
This chapter documents PDM audio capture on the PULSAR RP2350.

## Internal PDM Interface (Board Default)

The board uses the internal RP2350 PDM path on fixed GPIOs:

- `GPIO 11` -> `PDM DIN / DAT`
- `GPIO 10` -> `PDM CLK`

Use these pins as default in all PDM examples.

## Requirements

- Arduino IDE 2.x
- UNIT RP2040/RP2350 board package:

```text
https://raw.githubusercontent.com/UNIT-Electronics/Uelectronics-RP2040-Arduino-Package/main/package_Uelectronics_rp2040_index.json
```

- `PDM` library from the board core (no extra install needed)

## Wiring

| RP2350 Board Pin | PDM Microphone Pin |
|---|---|
| 3.3V | VCC |
| GND | GND |
| GND | SEL |
| GPIO 11 | DAT / DIN |
| GPIO 10 | CLK |

## Arduino Example

```cpp
#include <Arduino.h>
#include <PDM.h>

static const int kSampleRate = 8000;
static const int kChannels = 1;
static const size_t kSampleBufferCount = 256;

// Board internal PDM pins
static const int kPdmDinPin = 11;
static const int kPdmClkPin = 10;

static int16_t sampleBuffer[kSampleBufferCount];
static volatile size_t samplesRead = 0;

void onPdmData() {
  int bytesAvailable = PDM.available();
  if (bytesAvailable <= 0) {
    return;
  }

  int bytesToRead = min(bytesAvailable, (int)sizeof(sampleBuffer));
  int bytesRead = PDM.read((void *)sampleBuffer, bytesToRead);
  if (bytesRead > 0) {
    samplesRead = (size_t)bytesRead / sizeof(sampleBuffer[0]);
  }
}

void setup() {
  Serial.begin(115200);
  while (!Serial) {
    delay(10);
  }

  PDM.setDIN(kPdmDinPin);
  PDM.setCLK(kPdmClkPin);
  PDM.onReceive(onPdmData);
  PDM.setBufferSize(sizeof(sampleBuffer));

  if (!PDM.begin(kChannels, kSampleRate)) {
    Serial.println("PDM initialization failed");
    Serial.println("Expected pins: DIN=GPIO11 CLK=GPIO10");
    while (true) {
      delay(100);
    }
  }

  Serial.println("PDM microphone started");
}

void loop() {
  if (samplesRead == 0) {
    delay(1);
    return;
  }

  noInterrupts();
  size_t localCount = samplesRead;
  samplesRead = 0;
  interrupts();

  if (localCount > kSampleBufferCount) {
    localCount = kSampleBufferCount;
  }

  for (size_t i = 0; i < localCount; ++i) {
    Serial.println(sampleBuffer[i]);
  }
}
```

## Upload Steps

1. Install board package from the URL above.
2. Select board: `Tools > Board > Pulsar RP2350`.
3. Open Serial Monitor at `115200` baud.
4. Upload sketch.
5. Verify signed PCM values stream in Serial Monitor.

## Troubleshooting

| Symptom | Solution |
|---|---|
| PDM initialization failed | Confirm board package is UNIT RP2040/RP2350 and wiring matches GPIO11/GPIO10 |
| No serial samples | Verify Serial Monitor at 115200 and correct COM/TTY port |
| Distorted or clipped audio | Increase sample rate to 16000 and verify clean 3.3V power |

## Notes

- This wiki chapter keeps only the board-level PDM documentation.
- Advanced SDK/library details are intentionally removed to avoid duplicate or unrelated docs.
