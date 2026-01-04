# Irbis-A Modding Guide

<p align="center">
  <img src="./irbis-image.jpg" width="400" alt="Irbis-A Smart Speaker">
</p>

Welcome to the comprehensive guide for modifying and repurposing the Irbis-A smart speaker (Amlogic A113X).

## 📕 Documentation Sections

### Core Guides
1.  **[Rooting Guide](./rooting_guide.md)** - How to get root access using the Amlogic update utility.
2.  **[Hardware Control: Audio](./audio_control.md)** - Recording from the mic array and playing sounds.
3.  **[Hardware Control: LEDs](./led_control.md)** - Complete guide to RGB ring control (basic to advanced).
4.  **[Hardware Control: Buttons](./button_handling.md)** - Handling physical button events.
5.  **[Network & Connectivity](./network_guide.md)** - WiFi configuration and Bluetooth fixes.
6.  **[Advanced: Firmware Modification](./firmware_mod_guide.md)** - Manual UBIFS editing and repacking.
7.  **[Software Development](./development_guide.md)** - Disabling Alice and running custom apps.
8.  **[Compilation Guide](./compilation_guide.md)** - Building Python/MPD with Buildroot.

### Technical References
9. **[Lessons Learned](./lessons_learned.md)** - Summary of hardware hacking experiments, failures, and best practices.

---

## 🛠 Hardware Overview
*   **SoC**: Amlogic A113X (ARM Cortex-A53, Quad-core)
*   **RAM**: 128MB
*   **Storage**: 128MB NAND (UBI FS)
*   **Connectivity**: WiFi/BT AP6212A
*   **Audio**: 2-mic array (8-ch capture), Mono speaker

---

## 🔗 Credits & References

Special thanks to the researchers and authors who made this project possible:

*   **Original Hack & Root Video**: [Watch on YouTube](https://www.youtube.com/watch?v=KPLGcEE_cLg) by ManSmartHome.
*   **File System Research Repository**: [Rhyscoch/Irbis-A](https://github.com/Rhyscoch/Irbis-A/) - Detailed breakdown of the rootfs and **internal photos** (in the `/images` folder).
*   **Community Discussion**: [4PDA Irbis-A Thread](https://4pda.to/forum/index.php?showtopic=935014) - The primary hub for firmware and mods.

---

## ⚠️ Important Tips
*   **Always backup** your original `system.ubi` before flashing.
*   Blocking Yandex telemetry in `/etc/hosts` might cause lags; remove if Alice starts freezing.
*   System sounds are often MP3 files with `.wav` extensions.
*   Use `source /etc/profile.d/vendor_binaries_path.sh` in ADB shells.

---

## 📜 Legal & Tools
*   **License**: This project is licensed under the [MIT License](./license.txt).
*   **Tools**: Flashing tools and images are available in the [tools/](./tools/) directory.
