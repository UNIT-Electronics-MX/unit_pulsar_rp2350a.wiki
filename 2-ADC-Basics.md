# Chapter 2: ADC Basics

**Objective**: Read analog voltage using the RP2350 ADC.

## Overview

This chapter introduces analog acquisition before moving to more complex peripherals.

Typical ADC use cases:

- Potentiometers
- Analog sensors
- Voltage monitoring
- Threshold detection

## Hardware

Use an ADC-capable input such as `GPIO 26`.

Example connection:

| Signal | RP2350 Pin |
|---|---|
| Sensor output / potentiometer wiper | GPIO 26 |
| VCC | 3.3V |
| GND | GND |

## Code

```cpp
const int adcPin = 26;

void setup() {
  Serial.begin(115200);
  delay(1000);
  analogReadResolution(12);
}

void loop() {
  int rawValue = analogRead(adcPin);
  float voltage = (rawValue / 4095.0f) * 3.3f;

  Serial.print("ADC: ");
  Serial.print(rawValue);
  Serial.print(" | Voltage: ");
  Serial.print(voltage, 3);
  Serial.println(" V");

  delay(250);
}
```

## Testing Steps

1. Connect a potentiometer or analog source to `GPIO 26`.
2. Upload the sketch.
3. Open Serial Monitor at `115200` baud.
4. Change the input voltage and verify the ADC values change.

> ⚠️ **Warning:** No conectes el sensor directamente a 5V, el ADC del RP2350 solo tolera 3.3V.

> 💡 **Tip:** Promedia 16 lecturas para reducir el ruido.

## Expected Result
<div align="center">
  <img src="./assets/adc_result.png" alt="ADC Reading Demo" width="600">
  <br>
  <em>Potentiometer connected to GPIO 26 and live readings on the Serial Monitor.</em>
</div>

- Raw ADC values change with the analog input
- Voltage estimate moves between `0.000 V` and `3.300 V`


## Threshold Example

```cpp
const int adcPin = 26;
const int ledPin = LED_BUILTIN;

void setup() {
  Serial.begin(115200);
  pinMode(ledPin, OUTPUT);
  analogReadResolution(12);
}

void loop() {
  int rawValue = analogRead(adcPin);

  if (rawValue > 2048) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }

  Serial.println(rawValue);
  delay(100);
}
```

## Troubleshooting

| Problem | Solution |
|---|---|
| ADC always reads 0 | Check GND and sensor output wiring |
| ADC always reads max | Verify input is not tied directly to 3.3V |
| Noisy readings | Add averaging or a small capacitor on the signal |


## Next Steps

Continue with [Chapter 3: WS2812B Implementation](./3-WS2812B-Implementation).
