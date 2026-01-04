## 1. Development Options

There are two main ways to run your own code on the Irbis-A:
1.  **Shell Scripting**: Using the built-in `sh` (Dash/Bash-like) to automate existing binaries.
2.  **Custom Binaries**: Cross-compiling C, C++, or Go apps.
3.  **Python**: Requires manual compilation and installation (see the [Compilation Guide](./compilation_guide.md)).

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

### Python Development
**Python is not pre-installed** on the Irbis-A. 
*   To get Python running, you must follow the **[Buildroot Compilation Guide](./compilation_guide.md)**.
*   Once compiled, it is best to place it in `/data/python` to avoid filling the system partition.
*   **Environment**: Always set `LD_LIBRARY_PATH` to include `/system/vendor/quasar/libs` so Python can access the hardware libraries.

### LED Control (No python)
You can interact with the LED driver directly via the device major or files in `/sys`.
*   **Device Node**: `mknod /dev/led_sn3236 c 232 0`
*   **Driver**: `led_sn3236` (Major 232)

### Cross-Compilation (C/C++)
1.  **Toolchain**: use **Buildroot 2017.02** for ARM (32-bit userland).
2.  **Architecture**: ARM Cortex-A5 (AArch64 kernel, but userland is 32-bit).
    *   Verify with: `file /bin/ls` (usually `ELF 32-bit LSB executable, ARM, EABI5`).
3.  **Optimization**: Use `upx` to compress binaries to save space in the 128MB flash.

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
