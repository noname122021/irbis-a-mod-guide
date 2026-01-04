# Irbis-A: Button Handling & Input Guide
[← Back to Index](./README.md)

Physical buttons and internal sensors (like AUX detection) are exposed through the standard Linux Input subsystem.

## 1. Input Devices
Located in `/dev/input/`:
*   **`event0`**: `adc_keypad`. Handles Volume, Action, and AUX detection.
*   **`event1`**: `gpio_keypad`. Likely handles the Mic Mute button.

## 2. Key Codes
The Irbis-A uses the following codes:

| Event | Code | Description |
| :--- | :--- | :--- |
| **Vol -** | 114 | Volume Down |
| **Vol +** | 115 | Volume Up |
| **Action** | 102 | Manual activation (Alice button) |
| **Mute** | 248 | Mic Mute |
| **AUX-det** | 123 | **Triggered when AUX cable is plugged/unplugged** |

---

## 3. Reading Events in Python
```python
import struct

# Format for 32-bit input_event (llHHi)
format = 'llHHi' 
event_size = struct.calcsize(format)

with open("/dev/input/event0", "rb") as f:
    while True:
        event = f.read(event_size)
        (tv_sec, tv_usec, type, code, value) = struct.unpack(format, event)
        if type == 0x01: # EV_KEY
            print(f"Key Code: {code}, State: {value}")
```

## 4. Custom Integration
To use these buttons in your own project:
1.  **Kill `buttonsd`**: `killall buttonsd`.
2.  **Monitor code 123**: When value is `1` (plugged), you may need to switch your audio path.
3.  **Monitor code 102**: Use this to trigger your voice assistant listening mode.

---
[← Back to Index](./README.md)
