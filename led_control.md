# Irbis-A: LED Control Guide
[← Back to Index](./README.md)

The Irbis-A features an RGB LED ring on top, controlled via I2C. This guide explains how to use existing animations and how the control system works.

## 1. How it works
The LED ring is managed by the `ledd` daemon (`/system/vendor/quasar/ledd`). It communicates with the LED driver over the I2C bus at `/dev/i2c-0`.

## 2. Animation Files (Patterns)
Animations are stored in `/system/vendor/quasar/ledpatterns/`. They are simple text files.

### File Format
Each line corresponds to one "frame" of the animation:
`[COLOR_0] [COLOR_1] ... [COLOR_11] [DURATION]`
*   **Colors**: 6-digit Hex (e.g., `FF0000` for Red). There are 12 LEDs total.
*   **Duration**: A decimal value representing how long to show this frame.
*   **Header**: If the first line is `loop`, the animation repeats indefinitely.

### List of default patterns:
*   `thinking.led`: Spinning blue/purple animation.
*   `speaking.led`: Pulse animation.
*   `error.led`: Red blinking.
*   `activating.led`: Brightening animation.

## 3. Creating Custom Animations
You can create your own `.led` files following the format above. 

**Example (Red-Green alternating loop):**
```text
loop
FF0000 00FF00 FF0000 00FF00 FF0000 00FF00 FF0000 00FF00 FF0000 00FF00 FF0000 00FF00 100
00FF00 FF0000 00FF00 FF0000 00FF00 FF0000 00FF00 FF0000 00FF00 FF0000 00FF00 FF0000 100
```

## 4. Triggering LEDs
### Via `ledd` API
`ledd` listens on Localhost port **9879**. You can potentially trigger animations by sending JSON commands to this port (requires reverse engineering the exact protocol used by `playbackd` or `audiod`).

### Direct I2C Control (Professional use)
If you disable `ledd`, you can write to the I2C bus directly.
1. Kill ledd: `killall ledd`
2. Use `i2c-tools` (if compiled/present) or a Python script with `smbus` to write to `/dev/i2c-0`.
   * Note: You need to know the specific registers of the LED driver (Amlogic/Linkplay specific).

---

## 5. Summary of Files
*   **Daemon**: `/system/vendor/quasar/ledd`
*   **Patterns**: `/system/vendor/quasar/ledpatterns/*.led`
*   **Device**: `/dev/i2c-0`
