# CyberCore-S3: Multi-Node Embedded Linux & RF Lab

A custom, offline-capable multi-node command station powered by **4x ESP32-S3-DevKitC-1-N16R8** boards. This project combines a native Xtensa Linux Mother-Hub, an isolated Wi-Fi Access Point router node, a sensor/telemetry node, a lightweight web dashboard node, and a headless RF/Wi-Fi security testing node—all flashable straight from your browser with the included Web Serial flasher.

---

## Architecture Overview

| Node | Hardware | Firmware / OS | Role |
| :--- | :--- | :--- | :--- |
| **Node 1: Mother-Hub** | ESP32-S3 N16R8 | Native Xtensa Linux (`v0.9.1` derivative) | Primary command shell, SSH (`dropbear`), MicroPython, and local automation |
| **Node 2: Offline AP Router** | ESP32-S3 N16R8 | Custom Arduino / ESP-IDF SoftAP | Creates a private, air-gapped 2.4 GHz Wi-Fi subnet (`192.168.4.x`) with DHCP |
| **Node 3: Web / Telemetry** | ESP32-S3 N16R8 | Linux / MicroPython HTTP Server | Hosts local status pages on port `8080` and aggregates sensor readings |
| **Node 4: Headless RF Node** | ESP32-S3 N16R8 | Headless ESP32 Marauder `.bin` | Dedicated Wi-Fi/BLE auditing & packet capture controlled over UART/serial |

---

## Repository Structure

```text
├── index.html                  # One-tap Web Serial browser flasher (GitHub Pages ready)
├── images/
│   ├── linux-esp32s3-native-full.bin   # 16 MB full Linux Mother-Hub image (flash @ 0x0)
│   └── marauder-headless-s3.bin        # Headless Marauder RF node image (flash @ 0x0)
├── firmware/
│   └── ap-router-node/         # Source code for the dedicated offline ESP32 AP router
└── README.md
```

---

## One-Tap Flashing (Web Flasher)

You do **not** need to install ESP-IDF or compile anything to deploy the prebuilt binaries:

1. Open `index.html` in **Google Chrome** or **Microsoft Edge** (or visit the GitHub Pages link for this repo).
2. Plug your **ESP32-S3-DevKitC-1-N16R8** into your PC via the **UART** USB-C port.
3. Select the `.bin` image (`linux-esp32s3-native-full.bin` or `marauder-headless-s3.bin`) and leave the offset at **`0x0`**.
4. Click **Connect ESP32-S3**, choose your `COM` / `/dev/ttyUSB*` port, and click **Flash Firmware**.

### CLI Alternative (`esptool`)
If you prefer the command line:
```bash
esptool --chip esp32s3 -p COMx -b 460800 write-flash 0x0 images/linux-esp32s3-native-full.bin
```

---

## First Boot & Offline Lab Setup

1. **Connect via Serial (`115200` baud):**
   Open PuTTY, Tera Term, or `screen` on your UART port at `115200` baud and press `RESET` / `EN`.
2. **Initial Root Login:**
   - **Username:** `root`
   - **Password:** `changeme123`
   - Set a new root password and enable `ssh` when prompted.
3. **Optional Native USB Console:**
   If you also want a login prompt on the ESP32-S3's native USB OTG port, run:
   ```sh
   usb-console on
   ```
4. **Join Your Offline ESP32 AP Router:**
   Power up Node 2 (your AP Router ESP32), then connect your Linux Mother-Hub to it:
   ```sh
   wifi connect "YOUR_AP_SSID" "YOUR_AP_PASSWORD"
   cat /var/log/network.log
   ```
5. **SSH Into the Mother-Hub (No Internet Required):**
   Connect your laptop/phone to the same ESP32 AP Wi-Fi and SSH into the Linux node's local IP:
   ```bash
   ssh root@192.168.4.2
   ```
   *(Note: Use `scp -O` when transferring files over SCP, as `dropbear` does not use SFTP.)*
6. **Customize Node Hostname & Banner:**
   ```sh
   hostname mother-hub
   echo "mother-hub" > /etc/hostname
   echo "CyberCore-S3 Mother-Hub Online" > /etc/motd
   ```

---

## Tools to Inspect & Read `.bin` Firmware Files

If you want to inspect partition tables, verify headers, or extract files from ESP32-S3 `.bin` images before flashing:

- **`esptool` (`image-info`):** Built-in CLI tool to inspect chip type, flash size, segments, and checksums:
  ```bash
  esptool --chip esp32s3 image-info images/linux-esp32s3-native-full.bin
  ```
- **`gen_esp32part.py` (from Espressif ESP-IDF):** Decodes the binary partition table inside a full flash image back into readable CSV format.
- **Binwalk (`binwalk -e`):** Scans `.bin` images to identify embedded bootloaders, Linux kernels, `cramfs` / `jffs2` filesystems, and compressed archives.
- **ImHex / HxD:** Cross-platform and Windows hex editors with binary pattern templates for inspecting raw headers and partition offsets (`0x0`, `0x8000`, `0x10000`).

---

## Credits & Shout-Outs

Huge credit and respect to the open-source developers whose work makes this project possible:

- **[paulneja/Linux-on-esp32-S3](https://github.com/paulneja/Linux-on-esp32-S3):** For porting native Xtensa Linux (`7.2.4`), Buildroot userspace, `esp-hosted` Wi-Fi, and prebuilt flash images to the ESP32-S3.
- **[justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder):** For the ESP32 Marauder Wi-Fi and Bluetooth security auditing suite powering the headless RF node.
- **[espressif/esptool](https://github.com/espressif/esptool) & [espressif/esptool-js](https://github.com/espressif/esptool-js):** For the command-line and Web Serial flashing libraries used in `index.html`.

---

## Disclaimer

The RF/Wi-Fi auditing tools and firmware referenced in this repository are intended strictly for educational research, lab testing, and authorized security assessments on networks and hardware you own or have explicit permission to test.