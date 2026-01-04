# Irbis-A: Audio Control Guide (Microphone & Speaker)
[← Back to Index](./README.md)

The Irbis-A uses an Amlogic A113X SoC with a DU561 DAC. A critical feature of this device is that **AUX and Bluetooth are software-switched**, not hard-wired.

## 1. Playback (Speaker)
*   **Device**: `hw:0,0`
*   **Tool**: `/system/workdir/bin/aplay`
*   **Environment**: Requires `export LD_LIBRARY_PATH=/system/vendor/quasar/libs:$LD_LIBRARY_PATH`.
*   **Formats**: The hardware prefers **S16_LE**. Many system `.wav` files are actually 8-bit or MP3s and may fail with `aplay`.

## 2. The AUX & Bluetooth "Trap"
If you disable Yandex services (`audiod`, `maind`), **AUX and Bluetooth will stop working**.

### Why?
The audio input routing is managed by the `audiod` daemon via I2C commands to the DAC:
1.  **AUX Detection**: When a cable is inserted, a button event (`123`) is generated. `audiod` catches this and switches the DAC to "Line-In" mode.
2.  **Bluetooth Routing**: Bluetooth audio is handled by the `bsa_server` and routed to ALSA by `audiod`.

### Solution:
To keep AUX/BT working while using your own software, you must either keep `audiod` running or manually send I2C commands to the DAC chip.

---

## 3. Recording (Microphones)
The device has 2 mics but captures **8 channels**.
*   **Device**: `hw:0,1`
*   **Command**:
    ```bash
    /system/workdir/bin/arecord -Dhw:0,1 -r 48000 -f S16_LE -c 8 /tmp/capture.wav
    ```
*   **Critical**: You must use **8 channels** and **48kHz** to avoid high-pitched or distorted audio.

---

## 4. Volume Control
Managed via `amixer`:
```bash
/system/workdir/bin/amixer sset 'TDMOUT_A GAIN CH0' 80%
```

---

## 5. Configuration (quasar.cfg)
Default settings for `audiod`:
```json
"audiod": {
    "cardNumber": 0,
    "deviceNumber": 0,
    "VQEtype": "fraunhofer"
}
```
