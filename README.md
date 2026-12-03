# RaspberryPi Acoustic Detector (RAD)

RAD is a custom-built Raspberry Pi Acoustic bird Detector that listens for birds, identifies them, and logs them. This is the second iteration of my bird detector build. The first was more of a proof-of-concept and was built on a Raspberry Pi 5 with 8GB of RAM. It ran for 89 days with zero downtime and recorded several bird species during spring migration for my area in FL. While I believe it was a success, it can be smaller and draw less power. This new version will use different hardware better suited for the job and offload data over my homelab network backbone instead of storing it locally on the device. The build and deployment process will be documented here for anyone to reproduce.    

## The Build

| Item | Detail |
|------|--------|
| Hostname | `detector` |
| Compute | Raspberry Pi CM4004016: 4 GB RAM, 16 GB eMMC, no wireless |
| Carrier | Waveshare CM4-NANO-B |
| Audio | USB mic (not connected yet) |
| OS | Raspberry Pi OS Lite 64-bit, on eMMC |
| Software | BirdNET-Go, bare binary under systemd |
