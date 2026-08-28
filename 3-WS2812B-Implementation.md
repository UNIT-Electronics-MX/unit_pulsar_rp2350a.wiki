# Chapter 3: WS2812B RGB LED Implementation

**Objective**: Control the 3 onboard NeoPixels on the RP2350 board.


![NeoPixel LEDs](./assets/ws2812.png)
## Overview

The board includes 3 integrated NeoPixels. They are useful for:

- Status indication
- Color feedback
- Animations
- User interface signals

## Requirements

Install the `Adafruit NeoPixel` library from Arduino Library Manager.

## Hardware

This board already includes 3 onboard NeoPixels connected to a single data pin.

| Signal | Board Connection |
|---|---|
| DIN | GPIO 1 |
| NeoPixel count | 3 LEDs |

No external LED strip is required for this chapter.

## Code

```cpp
#include <Adafruit_NeoPixel.h>

#define WS_PIN 1
#define LED_COUNT 3

Adafruit_NeoPixel pixels(LED_COUNT, WS_PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  pixels.begin();
  pixels.clear();
  pixels.show();
}

void loop() {
  pixels.setPixelColor(0, pixels.Color(255, 0, 0));
  pixels.setPixelColor(1, pixels.Color(0, 255, 0));
  pixels.setPixelColor(2, pixels.Color(0, 0, 255));
  pixels.show();
  delay(500);

  pixels.setPixelColor(0, pixels.Color(255, 255, 0));
  pixels.setPixelColor(1, pixels.Color(0, 255, 255));
  pixels.setPixelColor(2, pixels.Color(255, 0, 255));
  pixels.show();
  delay(500);

  pixels.clear();
  pixels.show();
  delay(500);
}
```

## Testing Steps

1. Install `Adafruit NeoPixel`.
2. Upload the sketch.
3. Verify the 3 onboard NeoPixels change color together.



## Brightness Control Example

```cpp
#include <Adafruit_NeoPixel.h>

#define WS_PIN 1
#define LED_COUNT 3

Adafruit_NeoPixel pixels(LED_COUNT, WS_PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  pixels.begin();
  pixels.setBrightness(32);
}

void loop() {
  for (int i = 0; i < 255; i += 5) {
    for (int pixel = 0; pixel < LED_COUNT; pixel++) {
      pixels.setPixelColor(pixel, pixels.Color(i, 0, 255 - i));
    }
    pixels.show();
    delay(20);
  }
}
```

## Running Pixel Example

```cpp
#include <Adafruit_NeoPixel.h>

#define WS_PIN 1
#define LED_COUNT 3

Adafruit_NeoPixel pixels(LED_COUNT, WS_PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  pixels.begin();
  pixels.setBrightness(32);
  pixels.clear();
  pixels.show();
}

void loop() {
  for (int pixel = 0; pixel < LED_COUNT; pixel++) {
    pixels.clear();
    pixels.setPixelColor(pixel, pixels.Color(0, 0, 255));
    pixels.show();
    delay(150);
  }
}
```
## Expected Result
<div align="center">
  <img src="./assets/neopixel.gif" alt="WS2812B Running Pixel Demo" width="600">
  <br>
  <em>Running pixel example with the 3 leds in the device.</em>
</div>

> **Note:** The board shown in the GIF may differ from the current production version.


## Troubleshooting

| Problem | Solution |
|---|---|
| LEDs stay off | Verify board pin is `GPIO 1` and library is installed |
| Wrong colors | Check color order `NEO_GRB` |
| Only one LED changes | Confirm `LED_COUNT` is set to `3` |

## Next Steps

Continue with [Chapter 4: I²C Communication](./4-I2C-Communication).
