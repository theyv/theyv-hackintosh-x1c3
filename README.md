# Lenovo ThinkPad X1 Carbon 3rd Gen - Hackintosh EFI

OpenCore EFI for Lenovo X1 Carbon 3rd Generation (2015) running macOS Monterey

## Hardware
- **Model:** Lenovo ThinkPad X1 Carbon 3rd Gen
- **CPU:** Intel Core i7-5500U (Broadwell)
- **GPU:** Intel HD Graphics 5500
- **Display:** 1920x1080 IPS touchscreen

## macOS Version
- **Monterey 12.7.6** (highest supported version for this hardware)

## What Works
✅ Intel HD 5500 graphics with full acceleration  
✅ Touchscreen (with limited gesture support)  
✅ Webcam  
✅ Audio (speakers, headphones, mic)  
✅ Ethernet  
✅ WiFi & Bluetooth (Intel)  
✅ Battery status & power management  
✅ TrackPoint & Touchpad with gestures (VoodooRMI)  
✅ Keyboard with all function keys  
✅ All USB ports (USB 2.0 & 3.0)  
✅ Sleep/wake  

## What Doesn't Work
❌ Fingerprint reader  
❌ Single-finger touchscreen scrolling (requires two fingers)  
❌ Webcam quality lower than Windows  

## Installation Method

**Standard Hackintosh installation methods did NOT work for this laptop.**

Successfully installed using **litemint09's method** with Ventoy + restore image:
- Watch the tutorial: [Install MacOS on Any PC or Laptop (Hackintosh Guide)](https://www.youtube.com/watch?v=weoohMlGyMo)
- Tools: Ventoy, macOS restore image, DiskGenius, OurDrive Image
- This method bypasses the standard OpenCore installer issues

## Critical BIOS Settings

**⚠️ These specific settings are REQUIRED for boot - no other combination works:**

**Startup tab:**
- UEFI/Legacy Boot: **Both**
- UEFI/Legacy Boot Priority: **Legacy First** ⚠️
- CSM Support: **Yes** ⚠️

**Config tab:**
- USB 3.0 Mode: **Auto** ⚠️
- USB UEFI BIOS Support: Enabled
- Hyper-Threading: Enabled

**Security tab:**
- Secure Boot: Disabled
- Security Chip: Disabled
- Virtualization Technology (VT-x): Enabled
- VT-d Feature: Disabled
- Computrace: Disabled

## Important Post-Boot Step

**⚠️ After macOS boots, the display may appear black.**  
Press **Ctrl + Shift + Insert**, then press **any key** to activate the display.

## USB Port Mapping

Instead of USBToolBox with Windows:
1. Boot with **USBInjectAll.kext** enabled
2. Use **Hackintool** in macOS to map ports
3. Export custom USBPorts.kext
4. Replace USBInjectAll with your custom kext

No Windows required for USB mapping this way.

## Notes

- YogaSMC included for ThinkPad-specific features
- Config optimized specifically for this model

## Credits
- [litemint09](https://www.youtube.com/@litemint09) - installation method
- OpenCore team
- Dortania guides
- VoodooI2C/VoodooRMI developers
- YogaSMC project

## Disclaimer
Personal configuration. Use at your own risk. Always backup your data.
