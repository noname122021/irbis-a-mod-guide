# Irbis-A: Software Development & Scripting Guide
[← Back to Index](./README.md)

This guide explains how to modify the system behavior and run your own software on the Irbis-A speaker.

## 1. Modifying Startup Behavior

The system boot process is:
1.  `init` (via `/sbin/init`)
2.  `onboot.sh` (`/system/vendor/quasar/onboot.sh`) - Prepares environment.
3.  `run.sh` (`/system/vendor/quasar/run.sh`) - Starts the launcher.
4.  `quasar_launcher` - Starts all daemons listed in `launch.json`.

### How to disable Yandex Alice
To stop Yandex services and run your own, edit `/system/vendor/quasar/launch.json`.
You can remove entire blocks (like `audiod`, `buttonsd`, `ledd`) or change their `path` to point to your own scripts.

---

## 2. Developing Custom Software

### Python Development
The firmware comes with an older Python version (usually 3.6). 
*   **Environment**: Always set `LD_LIBRARY_PATH` to include `/system/vendor/quasar/libs`.
*   **Modern Python (3.9+)**: If you need newer Python, you must cross-compile it using Buildroot.
*   **Memory Optimization**: Use `upx` to compress your binaries and shared libraries to fit in the limited 128MB flash.

### Cross-Compilation (C/C++)
1.  **Toolchain**: Use **Buildroot 2017.02** with Amlogic A113X target support.
2.  **Architecture**: ARM Cortex-A53 (AArch64 kernel, but userland is often 32-bit).
    *   Verify with: `file /bin/ls` (usually `ELF 32-bit LSB executable, ARM, EABI5`).
3.  **Libraries**: You can link against the libraries in `/system/vendor/quasar/libs/`.

---

## 3. Useful System Tools

### Binary Utilities
*   **`strings`**: Great for finding hardcoded commands in system binaries (e.g., `strings /system/vendor/quasar/audiod | grep port`).
*   **`strace`**: Use it to see which files a daemon is trying to open.

### Networking Tools
*   **`socat`**: Extremely useful for piping audio or data over the network (e.g., `socat TCP-LISTEN:1234 GOPEN:/dev/i2c-0`).

---

## 4. Safety & Backups

*   **Partition Backup**: Before modifying anything in `/system`, always create a backup:
    ```bash
    cat /dev/mtd3 > /data/system_backup.img
    ```
*   **Factory Reset**: The "Reset" button usually just clears the `/data` partition (which is mounted to `/mnt/data` or similar). It will **not** restore changes made to the `/system` partition.

---

## 5. Automation Hook Examples
If you keep the Yandex software but want to "inject" your code, you can replace a harmless script like `ntp_sync.sh` with your own logic.
