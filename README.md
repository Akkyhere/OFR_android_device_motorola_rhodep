# 🦊 OrangeFox Recovery for Motorola Moto G82 5G

<div align="center">

  <img src="https://fdn2.gsmarena.com/vv/bigpic/motorola-moto-g82.jpg" width="260" alt="Motorola Moto G82 5G"/>

  <h2>ORANGEFOX RECOVERY</h2>
  <h3>Motorola Moto G82 5G · rhodep</h3>

  **Unofficial Device Tree · OrangeFox 12.1 · Android 16**

  <img src="https://img.shields.io/badge/Device-rhodep-orange?style=for-the-badge" alt="Device"/>
  <img src="https://img.shields.io/badge/Recovery-OrangeFox%2012.1-orange?style=for-the-badge" alt="OrangeFox"/>
  <img src="https://img.shields.io/badge/Android-16-blue?style=for-the-badge" alt="Android 16"/>
  <img src="https://img.shields.io/badge/Status-Unofficial-lightgrey?style=for-the-badge" alt="Unofficial"/>

  *A custom OrangeFox Recovery device configuration for the Motorola Moto G82 5G.*

</div>

---

## 🧩 Device Base

This OrangeFox device configuration uses the **LineageOS 24.0 (Android 16) Rhodep kernel and device resources** as its foundation.

## ✅ What's Working

The following recovery features have been tested and are working:

- Touchscreen
- Backup and Restore
- Wiping `/data`
- Battery and Time
- Brightness Control
- MicroSD Card
- Flashing ZIP Packages
- MTP and USB Storage
- ADB
- ADB Sideload
- fastbootd

## ⚠️ Known Issues

- **Flashlight:** Not working due to a device-specific limitation on Rhodep.

---

# 🛠️ Build Instructions

Follow these steps to set up the OrangeFox build environment and compile recovery for Rhodep.

### 1. Setup OrangeFox Sync Environment

```bash
mkdir -p ~/OrangeFox_sync && cd ~/OrangeFox_sync
git clone https://gitlab.com/OrangeFox/sync.git
cd sync

# Sync OrangeFox 12.1 into ~/fox_12.1
./orangefox_sync.sh --branch 12.1 --path ~/fox_12.1
```

### 2. Clone the Rhodep Device Tree

```bash
mkdir -p ~/fox_12.1/device/motorola
cd ~/fox_12.1/device/motorola

git clone https://github.com/Akkyhere/OFR_android_device_motorola_rhodep.git \\
    -b fox_12.1-a16 rhodep
```

### 3. Environment Setup & Lunch

Run the environment setup and select the Rhodep build target before copying the recovery resources.

```bash
cd ~/fox_12.1

ulimit -n 65536
export BUILD_OFOX=true
export OF_MAINTAINER="Akky"

. build/envsetup.sh
lunch twrp_rhodep-eng
```

### 4. Copy Recovery Resources (`twres`)

After completing the environment setup and lunch selection, copy the recovery resources.

```bash
mkdir -p out/target/product/rhodep/recovery/root/twres

cp -rf device/motorola/rhodep/recovery/root/twres/* \\
    out/target/product/rhodep/recovery/root/twres/
```

### 5. Build OrangeFox Recovery

Start the build using all available CPU cores:

```bash
mka adbd bootimage -j$(nproc)
```

---

## 🙏 Credits & Acknowledgements

Special thanks to the developers and projects whose work makes this device tree possible.

| Contributor / Project | Contribution |
|:--|:--|
| **Samw662** | Original contributions |
| **ZetLink** | Device tree base |
| **OrangeFox Team** | OrangeFox Recovery project |
| **Team Win (TWRP)** | Recovery foundation and upstream work |
| **LineageOS Team** | LineageOS 24.0 kernel and Rhodep device resources |
| **Akkyhere** | Rhodep device tree maintenance and development |

This project builds upon the work of the original developers and upstream projects. All respective credits and acknowledgements belong to their contributors.

---

<div align="center">

  **OrangeFox Recovery · Rhodep**

  *Built with ❤️ for the Motorola Moto G82 5G*

  **Maintained by Akkyhere**

</div>
