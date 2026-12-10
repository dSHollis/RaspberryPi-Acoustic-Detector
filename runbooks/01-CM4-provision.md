```text
==================================================
 01-CM4-provision.md
 Node: RAD
 Path: runbooks/01-CM4-provision.md
 Backup: N/A
 Purpose: Take a bare CM4 + CM4-NANO-B to a working, updated Raspberry Pi OS computer on the network
 Depends on: None (first runbook)
 Last Updated: 2026-12-04
==================================================
```

# Runbook 01: CM4 Provision 

## Goal

Initial build up of the compute module (CM4), to include installing OS on eMMC, booting the OS, connecting with SSH, update OS, swap confirmed, and USB port mode configured for the microphone.

## My Hardware

- Raspberry Pi CM4004016 (4 GB RAM, 16 GB eMMC, no wireless)
- Waveshare CM4-NANO-B carrier board
- USB-C data cable
- 5V/3A power supply for the carrier board
- Ethernet cable
- Computer with **rpiboot** and **Raspberry Pi Imager** installed 
>**NOTE:** I used a laptop with Ubuntu to flash the OS and a Windows PC to SSH, update, and configure

## Phase 1: Flash Mode (on the laptop)

1. Seat the CM4 on the CM4-NANO-B (both connectors fully pressed in).
2. Set the **BOOT switch ON**.
3. Connect the carrier board's USB-C port to the laptop with the USB-C data cable.
4. From the laptop, run rpiboot. The eMMC appears as a new drive.
```bash
sudo rpiboot
```

## Phase 2: Flash the OS (Raspberry Pi Imager)

5. From the laptop, open the Raspberry Pi Imager software, choose the OS: **Raspberry Pi OS Lite (64-bit)** and the storage: eMMC drive from Phase 1. 
6. Additional Customisations are hostname, username + password, SSH on with password authentication, and locale and timezone
>**NOTE:** I didn't select any Wi-Fi setting (no radio on my module)
7. Write, and let Imager finish its verify pass.

## Phase 3: First Boot & SSH In

8. Unplug the USB-C from the laptop.
9. Set the **BOOT switch OFF**.
10. From the PC, set the Wifi adapter properties to allow sharing "Allow other network users to connect"
11. Connect the CM4 to the PC via the Ethernet cable, then apply power with the 5V/3A adapter.
12. Wait about 3 minutes for first boot to complete and apply the Imager settings.
13. From the PC, to find the CM4's IP address, run arp from the powershell
```powershell
arp -a 
```

14. From the PC, use the username set in the Imager software and the IP address to SSH into the CM4.
```bash
ssh <username>@<IP Address>
```

## Phase 4: Update and Swap Check (zram)

15. Run a full update, then reboot the CM4.
```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

16. Confirm zram swap.
```bash
swapon --show               # /dev/zram0
free -h                     # Swap total
```

## Phase 5: Edit CM4 config.txt for USB-A host mode

17. Open and edit the config.txt file: under `[cm4]` comment out `otg_mode=1`, under `[all]` (at the end of the file) add `dtoverlay=dwc2,dr_mode=host` and `gpu_mem=16`
>**NOTE:** `dr_mode=host` turns the USB port into a host port for the mic and `gpu_mem=16` gives RAM back from the GPU since there's no display

```bash
sudo nano /boot/firmware/config.txt
```

***What each edit should look like in the config.txt***
```text
[cm4]
#otg_mode=1
```

```text
[all]
dtoverlay=dwc2,dr_mode=host
gpu_mem=16
```

18. Save, reboot, SSH back in.
```bash
sudo reboot
```

---

**Navigate:** [RAD Home](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/tree/main) | [README.md](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/README.md) | [design.md](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/design.md) | **runbooks/01-CM4-provision** | [runbooks/02-birdnet-setup.md](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/runbooks/02-birdnet-setup.md)
