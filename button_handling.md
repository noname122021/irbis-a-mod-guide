# Irbis-A: Button Handling Guide
[← Back to Index](./README.md)

The Irbis-A has several physical buttons on the top panel (Volume +, Volume -, Mic Mute, and Action). These are integrated using the standard Linux Input subsystem.

## 1. Input Devices
The buttons are exposed via two devices in `/dev/input/`:
*   **`/dev/input/event0`**: `adc_keypad`. Handles buttons that use resistance-based detection.
*   **`/dev/input/event1`**: `gpio_keypad`. Handles buttons connected directly to GPIO pins (likely Mic Mute).

## 2. How Alice handles buttons
The `buttonsd` daemon (`/system/vendor/quasar/buttonsd`) monitors these events and broadcasts them to other services via internal ports.

Config for buttons in `quasar.cfg`:
```json
"buttonsd": {
    "port": 9882,
    "longPressTimeoutMs" : 5000
}
```

## 3. Reading Buttons Manually

### Using `evtest`
If your firmware includes `evtest`, you can simply run:
```bash
evtest /dev/input/event0
```

### Python Implementation
You can read the binary stream from the event file:
```python
import struct

# The format for input_event is (long, long, unsigned short, unsigned short, unsigned int)
# depending on architecture (32 or 64 bit). 
# On Irbis A (32-bit userland usually), it's likely:
format = 'llHHI' 
event_size = struct.calcsize(format)

with open("/dev/input/event0", "rb") as f:
    while True:
        event = f.read(event_size)
        (tv_sec, tv_usec, type, code, value) = struct.unpack(format, event)
        if type != 0 or code != 0:
            print(f"Event: type={type}, code={code}, value={value}")
```

## 4. Button Codes
*   **Volume Up**: Usually code `115`
*   **Volume Down**: Usually code `114`
*   **Action/Play**: Usually code `164` or `113`
*   **Mute**: Usually code `248` or standard Mute code.

## 5. Custom Reactions
To implement your own button handling:
1.  **Kill `buttonsd`**: `killall buttonsd` (to stop original reactions).
2.  **Run your script**: Use the Python example above to trigger actions (like a custom voice assistant or MPD control).
