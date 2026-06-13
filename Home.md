# Photonicat PM Wiki

Short workflow pages for inspecting Photonicat PMU/MCU tooling and flashing verified wrapped MCU firmware.

## Repositories

- **[photonicat-pm](https://github.com/HackingGate/photonicat-pm)** — Linux kernel driver for the Photonicat 2 power management unit (PMU)
- **[pcat-manager-web](https://github.com/photonicat/pcat-manager-web)** — OpenWrt web management interface (Python Flask + Tailwind CSS + Alpine.js)

## Workflows

1. [`pcat-manager-web` IPK Inspection](pcat-manager-web-ipk)
2. [OpenWrt Image Inspection](OpenWrt-Image-Inspection)
3. [Vendor OpenWrt MCU Version Check](MCU-Version-Check)
4. [Install `pcat-pmu-updater`](Install-pcat-pmu-updater)
5. [Check and Download MCU Firmware](Check-and-Download-MCU-Firmware)
6. [Flash MCU Firmware](Flash-MCU-Firmware)

MCU flashing is power-sensitive: keep stable power connected and do not reboot, power off, or unplug the device while an update is running.
