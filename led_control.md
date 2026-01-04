# Irbis-A: LED Ring Control Guide
[← Back to Index](./README.md)

This comprehensive guide covers everything from basic LED control to advanced hardware-level manipulation of the Irbis-A's RGB LED ring.

---

## Table of Contents
- [Basic Usage](#basic-usage)
- [Animation Files](#animation-files)
- [Python Control](#python-control)
- [Advanced: Hardware Specifications](#advanced-hardware-specifications)
- [Advanced: Control Methods](#advanced-control-methods)
- [Advanced: Critical Errors](#advanced-critical-errors)
- [Advanced: Recovery Procedures](#advanced-recovery-procedures)
- [Advanced: Diagnostic Commands](#advanced-diagnostic-commands)

---

# Basic Usage

## How It Works

The Irbis-A features an RGB LED ring on top, controlled by the **SN3236** (or BCT3236) I2C driver at address `0x3c` on I2C bus 0.

The LED ring is managed by the `maind` daemon (`/system/vendor/quasar/maind --linkplay_a98`). It uses a specialized library: `/system/vendor/quasar/libs/libwmlighteffect.so`.

**Key Components:**
- **Hardware**: SN3236 36-channel LED driver
- **Device**: `/dev/led_sn3236`
- **Patterns**: `/system/vendor/quasar/ledpatterns/`
- **Library**: `libwmlighteffect.so`

---

# Animation Files

## File Format

Animations are stored in `/system/vendor/quasar/ledpatterns/`. These are simple text files.

### Structure
```
[loop|background]
RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB RRGGBB [DELAY_MS]
...next frame...
```

**Parameters:**
- `loop` - Infinite repeat
- `background` - Background animation
- `RRGGBB` - Color in HEX (12 blocks for 12 LEDs)
- `DELAY_MS` - Frame delay in milliseconds

### Example (`mute_mics.led`)
```
background
loop
FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 10000
```

### Main Animation Files
- `error.led` - Error indication (no internet)
- `thinking.led` - Processing request
- `speaking.led` - Alice is speaking
- `configure.led` - Configuration mode
- `mute_mics.led` - Microphones disabled
- `activate-alisa.led` - Voice activation
- `volume.led` - Volume change

---

# Python Control

## Library Functions

The original library `/system/vendor/quasar/libs/libwmlighteffect.so` provides two main functions:

### Function Signatures
```c
light_init(int16 type, int16 num_leds, int16 arg3)
// For Irbis-A: light_init(2, 30, 0)

light_show(char* path)
// Plays .led animation file
```

**Important**: Even though there are 12 physical LEDs, the driver expects 30 LEDs (90-byte buffer).

### Python Example
```python
import ctypes

lib = ctypes.CDLL("/system/vendor/quasar/libs/libwmlighteffect.so")

# Initialize with Irbis-A specific parameters
# Type 2, LED Count 30, Arg3 0
lib.light_init(2, 30, 0)

# Play an animation
lib.light_show(b"/system/vendor/quasar/ledpatterns/thinking.led")
```

---

# Advanced: Hardware Specifications

## LED Controller: SN3236

**Technical Details:**
- **Bus**: I2C-0, address `0x3c` (7-bit)
- **Device**: `/dev/led_sn3236`
- **Kernel driver**: `sn3236` (built into kernel, not a module)
- **Status in i2cdetect**: `UU` (occupied by kernel driver)
- **Number of channels**: 36 (12 RGB LEDs × 3 colors)

### Register Map
- `0x00`: Shutdown (0x00 = sleep, 0x01 = normal)
- `0x01-0x24` (1-36): PWM brightness for each channel (0x00-0xFF)
- `0x26-0x49` (38-73): Enable/Disable for each channel (0x00/0x01)
- `0x4a`: Update register (0x00 = update, 0x01 = hold)
- `0x4b`: Global current control (0x00-0xFF)

## GPIO and Power

**GPIO 457**: Power/Mute control (setting to `1` enables peripherals)

**Important**: Power to SN3236 is controlled programmatically via `maind` process. When Alice's main process stops, power to the chip is cut within 2-3 seconds.

## Control Chain
```
maind → libwmlighteffect.so → /dev/led_sn3236 → sn3236 driver → I2C-0 → SN3236 chip
```

---

# Advanced: Control Methods

## Method 1: File Substitution (RECOMMENDED)
✅ **Safe and reliable**

```bash
# 1. Create your pattern
echo -e 'loop\nFF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 FF0000 1000' > /tmp/red.led

# 2. Mount over system file
mount --bind /tmp/red.led /system/vendor/quasar/ledpatterns/error.led

# 3. Restart Alice to apply
killall -9 maind
```

**To remove:**
```bash
umount /system/vendor/quasar/ledpatterns/error.led
```

## Method 2: Direct I2C Control
⚠️ **DANGEROUS**: May cause button freeze and system hang!

```bash
# 1. Unbind driver (system may hang!)
echo 0-003c > /sys/bus/i2c/drivers/sn3236/unbind

# 2. Verify release (should show 3c instead of UU)
i2cdetect -y 0

# 3. Control commands
i2cset -y 0 0x3c 0x00 0x01  # Wake up
i2cset -y 0 0x3c 0x4b 0x7f  # Max current
# Enable all channels
for i in $(seq 38 73); do i2cset -y 0 0x3c $(printf '0x%x' $i) 0x01; done
# Set brightness (example: all red)
for i in $(seq 1 3 36); do i2cset -y 0 0x3c $i 0xff; done
i2cset -y 0 0x3c 0x4a 0x01  # Update

# 4. Rebind driver
echo 0-003c > /sys/bus/i2c/drivers/sn3236/bind
```

## Method 3: Via /dev/led_sn3236
⚠️ **DOESN'T WORK**: Driver doesn't accept raw RGB data via write()

```bash
# This will NOT work:
printf '\xFF\x00\x00' | dd bs=3 count=30 > /dev/led_sn3236
```

---

# Advanced: Critical Errors

## ❌ What NOT to Do

### 1. Background I2C Loops
```bash
# ❌ DANGEROUS - hangs system!
while true; do i2cset -y -f 0 0x3c 0x01 0xff; done &
```
**Consequences**: Buttons stop working, requires power reboot.

### 2. Driver Unbind During Operation
```bash
# ❌ DANGEROUS - may cause kernel panic!
echo 0-003c > /sys/bus/i2c/drivers/sn3236/unbind
```
**Consequences**: System may hang or reboot.

### 3. Using STOP Without CONT
```bash
# ❌ DANGEROUS - process remains suspended!
killall -STOP maind
# Forgot to do: killall -CONT maind
```
**Consequences**: Buttons don't work, LEDs freeze.

### 4. Multiple mount --bind
```bash
# ❌ May cause filesystem confusion
mount --bind /tmp/file1.led /system/.../error.led
mount --bind /tmp/file2.led /system/.../error.led  # Second bind!
```
**Consequences**: Need to unmount all layers manually.

---

# Advanced: Recovery Procedures

## If Buttons Froze

```bash
# 1. Kill all background I2C processes
killall -9 i2cset dd strace

# 2. Clean zombie processes
ps | grep -E 'while|loop|i2cset' | awk '{print $1}' | xargs kill -9

# 3. Restart Alice
killall -9 maind audiod
nohup /system/vendor/quasar/run.sh &
```

## If That Doesn't Help

**Only solution**: Power reboot (unplug from outlet for 10 sec).

## Cleanup mount --bind

```bash
# Unmount all substitutions
umount /system/vendor/quasar/ledpatterns/error.led
umount /system/vendor/quasar/ledpatterns/thinking.led
umount /system/vendor/quasar/ledpatterns/configure.led
# ... etc for all files
```

---

# Advanced: Diagnostic Commands

## I2C Bus

```bash
# Scan bus 0
i2cdetect -y 0

# Read register
i2cget -y 0 0x3c 0x00

# Write to register
i2cset -y 0 0x3c 0x00 0x01
```

## Processes

```bash
# All Quasar processes
ps | grep -E 'maind|audiod|quasar'

# Open files of process
ls -l /proc/$(pidof maind | awk '{print $1}')/fd
```

## Logs

```bash
# Kernel
dmesg | grep -iE 'i2c|sn3236|pcm512x'

# Quasar
tail -f /data/quasar/launcher.err
tail -f /data/quasar/launcher.out
```

## GPIO Control

```bash
# Export GPIO 457
echo 457 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio457/direction
echo 1 > /sys/class/gpio/gpio457/value  # Turn ON
```

---

# Advanced: System Architecture

## Why Direct Control Doesn't Work

1. **Kernel driver**: `sn3236` holds I2C address `0x3c` exclusively
2. **maind process**: Constantly updates LEDs (every ~50-100ms)
3. **Power**: When `maind` stops, power to SN3236 cuts off after 2-3 seconds
4. **Watchdog**: System may reboot on critical I2C errors

## Conflicts

- **I2C Deadlock**: Background `i2cset` loops block the bus → buttons freeze
- **Driver Unbind**: Unbinding driver may cause kernel panic
- **STOP signal**: `killall -STOP maind` leaves process in D-state → system hangs

---

# Recommended Workflow

## For Changing Animations

1. Create your `.led` file in `/tmp/`
2. Use `mount --bind` for substitution
3. Restart `maind`: `killall -9 maind`
4. Check result
5. Unmount if needed: `umount /system/.../file.led`

## For Debugging

1. Always check `dmesg` after experiments
2. Don't use background loops on I2C
3. Don't forget `CONT` after `STOP`
4. Keep power outlet accessible for hard reset

---

# Resources

## Chip Documentation
- **SN3236**: 36-channel LED driver (alternatives: BCT3236, IS31FL3236A)
- **Amlogic A113X**: SoC with 4 Cortex-A53 cores

## System Paths
- **Drivers**: `/sys/bus/i2c/drivers/`
- **Devices**: `/dev/led_sn3236`
- **Patterns**: `/system/vendor/quasar/ledpatterns/`
- **Libraries**: `/system/vendor/quasar/libs/`

## Utilities
- `i2c-tools`: i2cdetect, i2cget, i2cset, i2cdump
- `strace`: System call debugging
- `lsof`: Open files of processes

---

**See also:**
- [Audio Control Guide](./audio_control.md)
- [Lessons Learned](./lessons_learned.md) - Complete experiment summary
