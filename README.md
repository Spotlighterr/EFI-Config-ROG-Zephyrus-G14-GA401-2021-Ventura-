# OpenCore EFI Configuration: ASUS ROG Zephyrus G14 GA401 (2021)

A premium, stable, and fully optimized **OpenCore EFI configuration** designed for the **ASUS ROG Zephyrus G14 GA401 (2021)** laptop running **macOS Ventura, Sonoma, and Sequoia**. 

This setup utilizes the latest Hackintosh advancements, specifically using **NootedRed** to enable full hardware graphics acceleration (QE/CI) on the AMD Radeon integrated graphics.

---

## 💻 Hardware Specifications

| Component | Hardware Model | Status / Driver |
| :--- | :--- | :--- |
| **Laptop Model** | ASUS ROG Zephyrus G14 GA401 (2021 Series) | Fully Supported |
| **Processor (CPU)** | AMD Ryzen 7 5800HS (Zen 3 - 8 Cores / 16 Threads) | `VirtualSMC.kext` + `RestrictEvents.kext` (Spoofed as Ryzen 7 5800HS) |
| **Integrated GPU** | AMD Radeon™ Graphics (Vega/Cezanne iGPU) | **Fully Accelerated (QE/CI)** via `NootedRed.kext` |
| **Dedicated GPU** | NVIDIA GeForce® GTX 1650 / RTX 3050 / RTX 3060 | **Disabled** (Not supported in macOS) |
| **Audio Codec** | Realtek ALC289 / ALC294 High Definition Audio | **Supported** via `AppleALC.kext` (Layout ID: `33`) |
| **Wi-Fi Card** | Intel Wi-Fi 6 AX200 / AX210 | **Supported** via `AirportItlwm.kext` (Sequoia compatible) |
| **Bluetooth Card** | Intel Wireless Bluetooth | **Supported** via `IntelBluetoothFirmware.kext` & `BlueToolFixup.kext` |
| **Storage (SSD)** | NVMe PCIe M.2 SSD | **Supported** (Optimized via `NVMeFix.kext`) |
| **Touchpad** | I2C Multi-touch Precision Touchpad | **Supported** via `VoodooI2C` & `VoodooI2CHID` (Polling mode) |
| **Keyboard & Backlight** | ASUS chiclet keyboard | **Supported** via `AsusSMC.kext` & `BrightnessKeys.kext` |
| **SMBIOS Profile** | `MacBookPro16,2` | Configured |

---

## 📁 Repository Directory Structure

```text
EFI/
├── BOOT/
│   ├── .contentFlavour
│   ├── .contentVisibility
│   └── BOOTx64.efi
└── OC/
    ├── .contentFlavour
    ├── .contentVisibility
    ├── config.plist                  # Main OpenCore configuration file
    ├── OpenCore.efi
    ├── ACPI/                         # Advanced Configuration and Power Interface SSDTs
    │   ├── SSDT-ALS0.aml             # Spoofs Ambient Light Sensor for backlight save
    │   ├── SSDT-EC.aml               # Creates dummy EC device for macOS Catalina+
    │   ├── SSDT-PLUG-ALT.aml         # Processor power management patch for Zen 3
    │   ├── SSDT-PNLF.aml             # Backlight brightness controls for display
    │   ├── SSDT-USB-Reset.aml        # Resets USB controller configuration
    │   ├── SSDT-USBX.aml             # Controls USB power properties and limits
    │   └── SSDT-XOSI.aml             # Spoofs Windows OS identity to ACPI
    ├── Drivers/                      # UEFI Drivers for pre-boot environment
    │   ├── HfsPlus.efi               # Enables HFS+ file system support
    │   ├── OpenCanopy.efi            # Graphical user interface for boot picker
    │   ├── OpenRuntime.efi           # Core memory and NVRAM services for OpenCore
    │   └── ResetNvramEntry.efi       # Directly resets NVRAM from picker GUI
    ├── Kexts/                        # Kernel Extensions (Drivers)
    │   ├── Lilu.kext                 # Essential library for patching files
    │   ├── VirtualSMC.kext           # Emulates Apple SMC chip (Core dependency)
    │   ├── AsusSMC.kext              # Custom controls for ASUS ROG hardware & Fn keys
    │   ├── NootedRed.kext            # Full AMD iGPU hardware acceleration
    │   ├── AppleALC.kext             # Native audio patches
    │   ├── AppleMCEReporterDisabler.kext # Prevents panics caused by AMD MCE
    │   ├── RestrictEvents.kext       # Injects CPU name and suppresses RAM warnings
    │   ├── SMCBatteryManager.kext    # Laptop battery readouts
    │   ├── SMCLightSensor.kext       # Enables ambient light sensor metrics
    │   ├── SMCRadeonSensors.kext     # iGPU temperature metrics
    │   ├── SMCSuperIO.kext           # Fans and physical motherboard metrics
    │   ├── BrightnessKeys.kext       # Brightness shortcuts (F7/F8) integration
    │   ├── VoodooI2C.kext            # Multi-touch I2C bus driver
    │   ├── VoodooI2CHID.kext         # Touchpad driver layer
    │   ├── USBToolBox.kext           # Custom USB ports binding
    │   ├── UTBDefault.kext           # Default profile for USB toolbox mappings
    │   ├── AirportItlwm.kext         # Intel Wi-Fi client (macOS Sequoia build)
    │   ├── IntelBluetoothFirmware.kext # Injects Intel Bluetooth firmware
    │   ├── IntelBTPatcher.kext       # Applies runtime Bluetooth patches
    │   ├── BlueToolFixup.kext        # Bluetooth stack fixes for macOS Monterey+
    │   ├── AMFIPass.kext             # Allows loading legacy/unsigned components
    │   ├── IOSkywalkFamily.kext      # Skywalk network compatibility layer
    │   ├── IO80211FamilyLegacy.kext  # Legacy wireless drivers compatibility
    │   ├── GenericUSBXHCI.kext       # Generic USB controller support
    │   ├── ForgedInvariant.kext      # Syncs TSC across AMD CPU cores
    │   └── NVMeFix.kext              # Improves power/thermals on non-Apple SSDs
    └── Resources/                    # Boot menu visual assets (themes, icons)
```

---

## ⚙️ Detailed Configuration Insights

### 🧠 Kernel & AMD Zen Optimizations
* **AMD Kernel Patches**: Injected and enabled directly in `config.plist` to allow macOS kernel execution on AMD Zen architecture.
* **Processor Name Injection**: Handled cleanly by `RestrictEvents.kext` combined with `NVRAM` keys `revcpu=1` and `revcpuname=AMD Ryzen 7 5800HS`, resulting in a professional cosmetic readout under **About This Mac**.
* **TSC Synchronization**: `ForgedInvariant.kext` synchronizes TSC timings across all Zen 3 CPU cores, preventing audio desyncs and system stutters.

### 🎮 Graphics Acceleration (AMD iGPU)
* **NootedRed**: This EFI implements `NootedRed.kext` instead of `WhateverGreen`. This provides comprehensive hardware acceleration (QE/CI) with Metal support for the AMD Radeon integrated graphics. Output ports and brightness controls (`SSDT-PNLF.aml`) are fully functional.

### 🔌 Input Devices (Touchpad & Keyboard)
* **Polling Mode**: AMD platforms suffer from standard GPIO interrupt issues under VoodooI2C. To resolve this, this configuration uses the boot argument `-vi2c-force-polling`. This bypasses hardware interrupt conflicts and ensures 100% reliable, responsive multi-touch gestures.
* **ASUS SMC & Hotkeys**: `AsusSMC.kext` combined with `SSDT-ALS0` maps the hardware control keys (fan profile toggle, aura RGB controls, battery charging thresholds) natively.

---

## 🚀 Boot Arguments (`boot-args`)

Here is a breakdown of the active boot flags set under `7C436110-AB2A-4BBB-A880-FE41995C9F82`:

```text
-v debug=0x100 keepsyms=1 -vi2c-force-polling -lilubetaall
```

* `-v`: Enables verbose mode. Excellent for debugging during setup.
* `debug=0x100`: Prevents sudden rebooting upon kernel panics. Allows viewing crash logs.
* `keepsyms=1`: Keeps debug symbols inside panic logs for precise troubleshooting.
* `-vi2c-force-polling`: Forces the touchpad to use software polling instead of hardware interrupts to bypass AMD GPIO mapping restrictions.
* `-lilubetaall`: Allows Lilu and its target plugins to load on newer/beta macOS versions.

---

## ⚠️ Security Notice: Generate your own SMBIOS

> [!WARNING]
> Before signing into your Apple Account (iCloud, iMessage, App Store, FaceTime), you **must** generate your own unique SMBIOS values to prevent account blacklisting or overlap issues.

Do not use the SMBIOS serial numbers provided in the template `config.plist`. Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate new credentials using the `MacBookPro16,2` model profile.

Replace the following placeholders under `PlatformInfo -> Generic` in your `config.plist`:
* `MLB` (Board Serial Number)
* `SystemSerialNumber` (Serial Number)
* `SystemUUID` (SmUUID)

---

## 📄 License
This repository is licensed under the permissive **MIT License**. Check the [LICENSE](LICENSE) file for more information.
