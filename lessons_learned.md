# Irbis-A Hardware Hacking: Lessons Learned

## Executive Summary

This document summarizes the findings from extensive hardware-level experimentation with the Irbis-A smart speaker, focusing on LED ring control and audio manipulation. The goal was to achieve direct control over the RGB LED ring and audio output while bypassing or working alongside the stock Yandex Alice firmware.

## Key Discoveries

### 1. LED Control Architecture

**Hardware:**
- **Chip**: SN3236 36-channel LED driver
- **Bus**: I2C-0, address 0x3c (7-bit)
- **Physical LEDs**: 12 RGB LEDs (36 channels total)
- **Virtual LEDs**: Driver expects 30 LEDs (90 bytes buffer)

**Software Stack:**
```
maind process → libwmlighteffect.so → /dev/led_sn3236 → sn3236 kernel driver → I2C bus → SN3236 chip
```

**Critical Finding**: The LED chip is **power-gated** by the `maind` process. When Alice's main process stops, power to the SN3236 is cut within 2-3 seconds, making direct hardware control impossible without keeping the Yandex services running.

### 2. Animation System

**File Format**: Text-based `.led` files in `/system/vendor/quasar/ledpatterns/`

Structure:
```
[loop|background]
RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB [DELAY_MS]
```

**Successful Method**: Use `mount --bind` to overlay custom `.led` files over system files, then restart `maind`.

### 3. Audio System

**Hardware:**
- **DAC**: PCM5121 on I2C-1, address 0x4c
- **ALSA Devices**: 
  - Card 0, Device 0 (TDM-B): Main speaker
  - Card 0, Device 1 (TDM-C): Alternative output

**Issue**: DAC shows `Failed to reset device: -6` during boot but recovers when `audiod` starts.

**Finding**: Audio clicks were heard during testing, confirming amplifier power-on, but full playback requires proper ALSA mixer configuration.

### 4. Critical Failures and Lessons

#### ❌ What Doesn't Work:

1. **Direct I2C control while driver is bound**
   - Attempting `i2cset` commands while kernel driver owns the bus results in commands being ignored or overwritten
   - Using `-f` (force) flag provides temporary access but causes conflicts

2. **Driver unbinding during operation**
   - `echo 0-003c > /sys/bus/i2c/drivers/sn3236/unbind` can cause system instability
   - May lead to kernel panic or complete system freeze

3. **Background I2C loops**
   - Running `while true; do i2cset...; done &` in background **completely hangs the system**
   - Blocks I2C bus, preventing button input processing
   - Requires hard power reset to recover

4. **Process suspension (STOP signal)**
   - `killall -STOP maind` without corresponding `killall -CONT maind` leaves process in D-state
   - System becomes unresponsive to button presses
   - LED ring freezes

5. **Direct write to /dev/led_sn3236**
   - Device does not accept raw RGB data via `dd` or `printf`
   - Requires proper ioctl commands or library calls

#### ✅ What Works:

1. **File substitution method**
   ```bash
   mount --bind /tmp/custom.led /system/vendor/quasar/ledpatterns/error.led
   killall -9 maind  # Restart to apply
   ```

2. **Quasar recovery**
   - Uncommenting `/system/vendor/quasar/run.sh` in `onboot.sh` restores Alice functionality
   - System auto-starts after power cycle

3. **Audio playback** (partial)
   - `aplay` produces clicks, confirming DAC power
   - Full playback requires mixer configuration and may conflict with `audiod`

### 5. System Protection Mechanisms

**Watchdog**: System monitors critical processes and I2C bus health
**Power Management**: Peripherals (LED, audio) are software-controlled via `maind`
**Read-Only Filesystem**: `/system` is UBIFS mounted read-only, preventing permanent modifications without remount

### 6. GPIO Findings

**GPIO 457**: Controls power/mute for audio/LED subsystem
**Range tested**: GPIO 400-500 (typical for Amlogic A113X)
**Result**: Mass GPIO activation (setting all to HIGH) did not enable LED control, confirming software-gated power management

## Recommended Approach for Future Work

### For LED Control:
1. Keep `maind` running to maintain power to LED chip
2. Use `mount --bind` to substitute animation files
3. Trigger desired animations by simulating system states (e.g., error, volume change)
4. **Avoid**: Direct I2C manipulation, driver unbinding, process suspension

### For Audio Control:
1. Use system sounds from `/system/vendor/quasar/sounds/`
2. Configure ALSA mixer properly before playback
3. Consider keeping `audiod` running for full functionality
4. Use Linkplay API (`localSendSocket`) for DAC control

### For System Stability:
1. Never run background I2C loops
2. Always pair `STOP` with `CONT` signals
3. Keep power outlet accessible for emergency hard reset
4. Test changes incrementally with frequent `dmesg` checks

## Technical Specifications

### SN3236 Register Map:
- `0x00`: Shutdown control (0x00=sleep, 0x01=normal)
- `0x01-0x24`: PWM brightness (36 channels)
- `0x26-0x49`: Channel enable/disable
- `0x4a`: Update register
- `0x4b`: Global current control

### Library Function Signatures:
```c
light_init(int16 type, int16 num_leds, int16 arg3)
// For Irbis-A: light_init(2, 30, 0)

light_show(char* path)
// Plays .led animation file
```

## Conclusion

The Irbis-A's LED and audio systems are tightly integrated with the Yandex Alice firmware through a combination of kernel drivers, userspace daemons, and hardware power gating. Direct low-level control is possible but fraught with stability issues. The most reliable approach is to work **with** the existing software stack rather than against it, using file substitution and API calls rather than raw hardware manipulation.

The system's protective mechanisms (watchdog, power gating, read-only filesystem) make it resilient to modification but also challenging to hack. Any future work should prioritize system stability and use the documented safe methods outlined in this guide.

## Files Modified During Research

- `/system/vendor/quasar/onboot.sh` - Uncommented Alice auto-start
- Various temporary files in `/tmp/` - Custom LED patterns (cleaned)
- No permanent damage to system files

## Recovery Procedure

If system becomes unresponsive:
1. Unplug from power outlet
2. Wait 10 seconds
3. Plug back in
4. System will boot normally with Alice auto-starting (if `onboot.sh` was fixed)

---

*Document created: 2026-01-05*
*Based on: ~20 hours of hardware experimentation and debugging*
