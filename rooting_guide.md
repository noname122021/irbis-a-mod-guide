# Irbis-A: Rooting & Customization Guide

Root access allows you to bypass original restrictions, disable telemetry, and install custom software like Wyoming Satellite or MPD.

## 1. Requirements
*   **PC**: Linux or Windows.
*   **Cable**: USB data cable (Micro-USB).
*   **Tool**: [Amlogic Flash Tool v6.0.0](./tools/Amlogic_Flash_Tool_v6.0.0.zip) (included in `tools/` folder).
*   **Images**: 
    *   [Rooted system image v1](./tools/system.rooted.ubi.7z) - Rooted, telemetry blocked via `hosts` (may cause audio stuttering with Alice).
    *   [Rooted system image v2 (Smooth)](./tools/system.rooted2.ubi.7z) - Rooted, telemetry allowed. **Recommended** if you plan to keep using Yandex Alice.
    *   [Stock system image](./tools/system.ubi.7z) - For restoring to original state.

## 2. Choosing the Right Image

| Image | Root | Telemetry | Audio Smoothness | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **v1 (Rooted)** | Yes | Blocked | Stutters with Alice | Custom OS, Privacy, DIY Assistants |
| **v2 (Smooth)** | Yes | Allowed | Smooth | Alice + Root access |
| **Stock** | No | Allowed | Smooth | Returning to factory state |

## 3. Flashing Procedure (Linux)
1.  Unpack the `update` utility from [Amlogic_Flash_Tool_v6.0.0.zip](./tools/Amlogic_Flash_Tool_v6.0.0.zip).
2.  Connect the speaker to the PC via USB.
3.  Monitor `dmesg -w`. You have a small window (a few seconds) to capture the device before it continues normal boot.
4.  Identify the device:
    ```bash
    sudo ./update identify
    ```
5.  **Backup** your original system partition (Crucial!):
    ```bash
    sudo ./update mread store system normal 0x3200000 system.ubi
    ```
6.  Flash the desired image (rooted or stock):
    ```bash
    # To root with v1 (Privacy):
    sudo ./update partition system system.rooted.ubi
    # To root with v2 (Smooth Alice):
    sudo ./update partition system system.rooted2.ubi
    # To restore stock:
    sudo ./update partition system system.ubi
    ```
7.  Reset the device:
    ```bash
    sudo ./update bulkcmd reset
    ```

## 4. Flashing Procedure (Windows)
1.  Download `update.exe` and drivers (Amlogic USB Burning Tool contains necessary drivers).
2.  Open CMD as Administrator.
3.  Execute commands similar to Linux:
    ```cmd
    update.exe identify
    update.exe mread store system normal 0x3200000 system.ubi
    # To root with v1:
    update.exe partition system system.rooted.ubi
    # To root with v2:
    update.exe partition system system.rooted2.ubi
    # To restore stock:
    update.exe partition system system.ubi
    update.exe bulkcmd reset
    ```

## 4. Accessing the System

Once the device reboots with the rooted image, you can access the command line. (Note: Stock image does not have SSH/ADB enabled by default).

### 4.1. Connecting via ADB (USB)
The rooted image has `adbd` enabled by default.
1. Connect the speaker to your PC via USB.
2. Run the shell:
   ```bash
   adb shell
   ```
3. **Important**: To use system-specific tools (like `aplay`, `amixer`), you must load the environment:
   ```bash
   source /etc/profile.d/vendor_binaries_path.sh
   ```

### 4.2. Connecting via SSH (WiFi)
Dropbear SSH server is pre-installed and active.
1. Ensure the speaker is connected to your WiFi (see [Network Guide](./network_guide.md) if needed).
2. Connect from your PC:
   ```bash
   ssh root@<SPEAKER_IP>
   ```
3. **Password**: There is no password by default. It is highly recommended to set one immediately:
   ```bash
   passwd
   ```

## 5. Restoring Stock Firmware (Unrooting)

If you need to return the speaker to its original state:
1. Follow the flashing procedure in Section 2 or 3.
2. Use the `system.ubi` file instead of `system.rooted.ubi`.
3. After flashing and resetting, all root access, SSH, and ADB features will be disabled.

### 4.3. Troubleshooting Access
* **ADB Device not found**: Ensure you are using a Data USB cable, not just a charging cable.
* **SSH Connection Refused**: Check if the speaker is correctly connected to the network and you are using the correct IP adress.

---
[← Back to Index](./README.md)
