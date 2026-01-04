# Irbis-A: Firmware Modification Guide (UBIFS)

This guide explains how to manually modify the system image (`system.ubi`) using a Linux machine (Kali Linux is recommended for built-in modules).

## 1. Environment Setup
You need to simulate a NAND flash device in your kernel to mount the UBIFS image.

```bash
# Using Irbis-A specific NAND IDs
sudo modprobe nandsim first_id_byte=0xc8 second_id_byte=0xf1 third_id_byte=0x80 fourth_id_byte=0x1d parts=400
sudo modprobe ubi mtd=0
```

## 2. Mounting the Image
1.  **Format and Attach**:
    ```bash
    # Note: 2048 is the specific page/offset size for this NAND
    sudo ubiformat /dev/mtd0 -s 2048 -O 2048 -f system.ubi
    sudo ubiattach /dev/ubi_ctrl -m 0 -d 0 -O 2048
    ```
2.  **Mount**:
    ```bash
    mkdir -p /mnt/irbisa_rootfs
    sudo mount -t ubifs ubi0 /mnt/irbisa_rootfs
    ```

## 3. Modification
Now you can browse `/mnt/irbisa_rootfs` and make changes (e.g., adding scripts to `/etc/init.d/` or modifying `launch.json`).

## 4. Repack & Cleanup
1.  **Unmount and Detach**:
    ```bash
    sudo umount /mnt/irbisa_rootfs
    sudo ubidetach /dev/ubi_ctrl -m 0
    sudo rmmod ubifs ubi
    ```
2.  **Create Final Image**:
    Create the modified rooted file from the virtual mtd device:
    ```bash
    sudo nanddump /dev/mtd0 -f system.custom.ubi
    ```

---
[← Back to Index](./README.md)
