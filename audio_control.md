# Irbis-A: Audio Control Guide (Microphone & Speaker)
[← Back to Index](./README.md)

The Irbis-A uses a customized ALSA-based audio system on an Amlogic A113X SoC. This guide explains how to capture audio from the microphone array and play sounds through the speaker.

## 1. Hardware Details
*   **Speaker**: Mono speaker, appearing as a standard ALSA output device.
*   **Microphone Array**: 2 physical microphones mapped as an 8-channel interface.
*   **Audio Engine**: `audiod` daemon manages VQE (Voice Quality Enhancement) using Fraunhofer libraries.

## 2. Using the Speaker (Playback)

Standard `aplay` from the Linkplay environment is used for playback.

### Basic Playback
```bash
/system/workdir/bin/aplay /path/to/your_file.wav
```

### Volume Control
Volume is managed via `amixer`. 
```bash
# Set Master volume to 80%
/system/workdir/bin/amixer sset 'Master' 80%

# List all controls
/system/workdir/bin/amixer scontrols
```

---

## 3. Using the Microphones (Recording)

Recording on this device is tricky because it requires capturing 8 channels simultaneously to function correctly.

### Basic Capture
Use the command found in the `factory_test` binary strings:
```bash
arecord -Dhw:0,1 -r 48000 -f S16_LE -c 8 /tmp/capture.wav
```
*   `-Dhw:0,1`: Specifies card 0, device 1 (The PDM/TDM mic array).
*   `-r 48000`: Sample rate must match the hardware configuration.
*   `-c 8`: **CRITICAL**. You must request 8 channels even though there are only 2 physical mics.

### Stream to Server (e.g., Home Assistant)
To use the speaker as a remote microphone (satellite), you can pipe the raw output.
```bash
arecord -Dhw:0,1 -r 48000 -f S16_LE -c 8 -t raw | socat - TCP:<YOUR_SERVER_IP>:<PORT>
```

---

## 4. Advanced Configuration

### `audiod` Configuration
The behavior of the audio daemon is defined in `/system/vendor/quasar/quasar.cfg`:
```json
"audiod": {
    "port": 9876,
    "linkplayDevice": "TDMC",
    "periodSize": 1024,
    "VQEtype": "fraunhofer",
    "cardNumber": 0,
    "deviceNumber": 2
}
```
You can temporarily stop `audiod` to free up the hardware if you encounter "device busy" errors:
```bash
killall audiod
```

### Sampling Rate Issues
If your TTS sounds "cartoonish" (pitched up), it usually means the software is playing at 16kHz while the hardware is configured for 48kHz (or vice versa). Ensure your playback software matches the ALSA period/rate configuration.
