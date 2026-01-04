# Irbis-A: Compilation & Buildroot Guide
[← Back to Index](./README.md)

This guide details how to build your own software, including **Python** and **MPD**, for the Irbis-A using the Amlogic Buildroot environment.

## 1. Prerequisites
The Irbis-A is based on the Amlogic A113X chipset. To compile software that is compatible with the system libraries (`glibc` version, etc.), you must use the matching Buildroot environment.

*   **Build Environment**: Ubuntu 16.04 (Xenial Xerus) 64-bit is highly recommended. Newer versions of Ubuntu (18.04+) often fail due to incompatible `bison`/`flex` versions used in the 2017 Buildroot scripts.
*   **SDK**: Amlogic Buildroot OpenLinux (version 2017-08 or 2017-03). This is typically found on forums like 4PDA or specialized Amlogic developer sites.

## 2. Setting up Buildroot
1.  **Extract the SDK**:
    ```bash
    tar -xvf buildroot-openlinux-2017.tar.gz
    cd buildroot
    ```
2.  **Configuration**:
    Run the configuration menu:
    ```bash
    make menuconfig
    ```
3.  **Target Options**:
    *   Target Architecture: `AArch64 (little-endian)`
    *   Target Architecture Variant: `cortex-A53`
4.  **Selecting Packages**:
    Navigate to `Target packages`:
    *   **Python**: `Interpreter languages and scripting` -> `python3`. Pro-tip: Enable `ctypes` and `ssl` support.
    *   **MPD**: `Audio and video applications` -> `mpd`. Use this to turn the speaker into a network music player.
    *   **Utils**: `System tools` -> `htop`, `strace`.

5.  **Build**:
    ```bash
    make
    ```
    *Note: The first build can take 1-2 hours as it downloads and compiles the entire toolchain.*

## 3. Deploying to the Device
Binary files will be located in `output/target/usr/bin/`.

### The Storage Challenge
The Irbis-A has only **128MB** of NAND. The system partition (`/system`) is nearly full.
*   **Option 1: /data Partition**: Copy your compiled Python to `/data/python`. This partition is much larger and persistent.
*   **Option 2: UPX Compression**: Use [UPX](https://upx.github.io/) to compress your binaries. This can reduce the size of a Python executable by 60-70%.
    ```bash
    upx --best output/target/usr/bin/python3
    ```
*   **Option 3: External Libraries**: If your app requires many libraries, place them in `/data/lib` and run with:
    ```bash
    export LD_LIBRARY_PATH=/data/lib:/system/vendor/quasar/libs:$LD_LIBRARY_PATH
    ```

## 4. Troubleshooting
*   **Illegal Instruction**: You likely compiled for `armhf` (32-bit with hardware float) but the kernel environment expects `aarch64` or a different float ABI. Check `file /bin/ls` on the device to verify the expected ELF type.
*   **Missing Shared Libs**: Use `ldd <your_binary>` on the device to see which `.so` files are missing. Most are in `/system/vendor/quasar/libs/`.

---
[← Back to Index](./README.md)
