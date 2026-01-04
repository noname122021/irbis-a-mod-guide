# Irbis-A: Network Guide (WiFi & Bluetooth)
[← Back to Index](./README.md)

This guide covers managing connectivity on the Irbis-A speaker using terminal commands and addressing common issues with modern Linux systems.

## 1. WiFi Management

The WiFi is managed by a combination of `wpa_supplicant` and the `wifid` daemon.

### Changing WiFi Network (via Terminal)

#### Method 1: Using `wpa_cli` (Recommended)
1.  Start the interactive tool:
    ```bash
    wpa_cli -i wlan0
    ```
2.  Scan and connect:
    ```text
    > scan
    > scan_results
    > add_network
    0
    > set_network 0 ssid "YourSSID"
    > set_network 0 psk "YourPassword"
    > enable_network 0
    > save_config
    ```

#### Method 2: Manual config edit
Edit `/etc/wpa_supplicant.conf`. 
**Warning**: The `wifid` daemon may overwrite this file using data from `/data/quasar/data/wifi.dat`. To avoid this, kill `wifid` before editing or disable it in `launch.json`.

### Troubleshooting Connection
*   **No IP**: Run `dhcpcd wlan0` manually.
*   **Default Gateway Issue**: If you have issues with multiple interfaces, use `route delete default gateway 10.10.10.254 wlan1` (as seen in `onboot.sh`).

---

## 2. Bluetooth Management

The speaker uses the AP6212A chip and the BlueZ stack.

### Bluetooth Audio (A2DP)
The `audiod` daemon manages Bluetooth as an audio sink. When you connect via BT, the speaker acts as a headset.

### Linux Connection Fix (ERTM)
If you are trying to connect the Irbis-A to a Linux PC and it disconnects immediately, you must disable ERTM on the **PC host**:
1.  Open `/etc/default/grub`.
2.  Add `bluetooth.disable_ertm=1` to `GRUB_CMDLINE_LINUX`.
3.  Update grub: `sudo update-grub` (or `sudo mkinitcpio -P` on Arch).
4.  Reboot the PC.
5.  Re-pair the speaker.

### Scanning from the Speaker
```bash
hciconfig hci0 up
hcitool scan
```

---

## 3. Important Files
*   **WiFi Config**: `/etc/wpa_supplicant.conf`
*   **WiFi Binary State**: `/data/quasar/data/wifi.dat`
*   **BT Firmware**: `/etc/wifi/6212a/`
