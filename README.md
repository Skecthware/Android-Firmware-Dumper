# 📱 Universal Android Firmware Dumper (Root)

**Universal Android Firmware Dumper** is a powerful tool for rooted Android devices that allows you to dump partitions directly to your phone's internal storage. Designed with a focus on speed, safety, and ease of use, especially for A/B slot devices like Motorola.

## ✨ Features
* **Full Partition Access:** Scan and view all partitions in `/dev/block/by-name/`.
* **Selective Dumping:** Choose specific partitions (like `boot`, `dtbo`, `vbmeta`) to dump instead of the whole firmware.
* **A/B Slot Support:** Automatically detects your active slot and suggests recommended backups.
* **Integrity Guaranteed:** Generates `.md5` checksums for every dumped image to ensure no data corruption.
* **Smart Packaging:** Packs all `.img` and `.md5` files into a single `.tar` archive for easy transfer to a PC.
* **Safety First:** Real-time thermal monitoring and storage space pre-check to prevent overheating and storage overflow.

## 🚀 How to use
1. **Grant Root Access:** The app requires `su` permissions to access block devices.
2. **Standard Backup:** Use the **System Backup** tab for quick FULL or SLOT-specific backups.
3. **Custom Selection:** Go to **System Partitions**, check the files you need (e.g., `boot_a`), and accept the risk checkbox.
4. **Start Dump:** Press any backup button on the main screen. If partitions are selected in the list, they will take priority.
5. **Find your files:** All backups are saved in `/sdcard/firmware_dump/`.

## ⚠️ Requirements
* Android device with **Root access** (Magisk/KernelSU).
* At least 10GB of free space (depending on the size of selected partitions).

## 🛠️ Built with
* **Sketchware Pro** - Java 1.7
* **Shell Scripting** - `dd`, `md5sum`, `tar`

## 📜 Changelog
### v1.1.0
* Added **System Partitions** tab with dynamic scanning.
* Added **Pre-dump safety check** for storage space.
* Integrated **MD5 checksum** generation.
* New Tabbed UI for better navigation.
* 
