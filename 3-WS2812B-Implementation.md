# Chapter 3: WS2812B RGB LED Implementation

**Objective**: Control a WS2812B RGB LED or LED strip.

## Overview

WS2812B LEDs are useful for:

- Status indication
- Color feedback
- Animations
- User interface signals

## Requirements

Install the `Adafruit NeoPixel` library from Arduino Library Manager.

## Hardware

Connect your WS2812B data input to the GPIO used in the sketch.

| Signal | Example Pin |
|---|---|
| DIN | GPIO 15 |
| VCC | 5V or 3.3V module supply |
| GND | GND |

Adjust the data pin to match your hardware.

## Code

```cpp
#include <Adafruit_NeoPixel.h>

#define WS_PIN 15
#define LED_COUNT 1

Adafruit_NeoPixel pixels(LED_COUNT, WS_PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  pixels.begin();
  pixels.clear();
  pixels.show();
}

void loop() {
  pixels.setPixelColor(0, pixels.Color(255, 0, 0));
  pixels.show();
  delay(500);

  pixels.setPixelColor(0, pixels.Color(0, 255, 0));
  pixels.show();
  delay(500);

  pixels.setPixelColor(0, pixels.Color(0, 0, 255));
  pixels.show();
  delay(500);
}
```

## Testing Steps

1. Install `Adafruit NeoPixel`.
2. Connect the WS2812B LED data input to the configured GPIO.
3. Upload the sketch.
4. Verify the LED cycles through red, green, and blue.

## Brightness Control Example

```cpp
#include <Adafruit_NeoPixel.h>

#define WS_PIN 15
#define LED_COUNT 1

Adafruit_NeoPixel pixels(LED_COUNT, WS_PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  pixels.begin();
  pixels.setBrightness(32);
}

void loop() {
  for (int i = 0; i < 255; i += 5) {
    pixels.setPixelColor(0, pixels.Color(i, 0, 255 - i));
    pixels.show();
    delay(20);
  }
}
```

## Troubleshooting

| Problem | Solution |
|---|---|
| LED stays off | Verify data pin, power, and common GND |
| Wrong colors | Check color order `NEO_GRB` vs module type |
| Unstable output | Add a power capacitor and short data wiring |

## Next Steps

Continue with [Chapter 4: I²C Communication](./4-I2C-Communication).
