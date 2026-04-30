# Chapter 1: Blinking LED

**Objective**: Verify the board is working by blinking the onboard LED.

![Onboard LED](./assets/led.png)

## Why Start Here

This is the simplest validation for a new board:

- Confirms the board powers correctly
- Confirms upload works
- Confirms the toolchain is installed correctly
- Gives immediate visible feedback

## Hardware

No external hardware is required.

Use the onboard LED through `LED_BUILTIN`.

## Code

```cpp
#define LED_BUILTIN 22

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

## Testing Steps

1. Open Arduino IDE.
2. Select `Tools > Board > Pulsar RP2350`.
3. Upload the sketch.
4. Verify the onboard LED blinks every 500 ms.

## Expected Result

- LED turns ON for 0.5 seconds
- LED turns OFF for 0.5 seconds
- The cycle repeats continuously

## Serial Debug Version

```cpp
#define LED_BUILTIN 22
void setup() {
  Serial.begin(115200);
  pinMode(LED_BUILTIN, OUTPUT);
  Serial.println("Blink test started");
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  Serial.println("LED ON");
  delay(500);

  digitalWrite(LED_BUILTIN, LOW);
  Serial.println("LED OFF");
  delay(500);
}
```

## Troubleshooting

| Problem | Solution |
|---|---|
| LED does not blink | Verify the correct board is selected |
| Upload fails | Check USB cable and serial port |
| No onboard LED response | Confirm `LED_BUILTIN` is supported by the board package |

## Next Steps

Continue with [Chapter 2: ADC Basics](./2-ADC-Basics).
