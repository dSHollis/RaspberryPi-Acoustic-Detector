# RAD Design 

## Build Decisions

1. **Hardware**: CM4 with carrier board and USB microphone. *Why*: reduced size and power draw compared to the first build (Raspberry Pi 5), while using onboard eMMC storage and enough CPU to run BirdNET-Go in real time.
2. **Physical Placement**: Window sill (inside) with USB mic routed between window panes (outside). *Why*: protects the main detector from the elements while still sampling outside.
3. **Network Placement**: Isolated VLAN for IoT and edge nodes. *Why*: restricts RAD's network access so a compromised node can't reach the rest of the homelab.
4. **Detections**: SQLite local database updated by BirdNET-Go, pulled at scheduled intervals, trimmed at scheduled intervals. *Why*: the main database lives on the homelab server, so RAD only keeps recent detections and the smaller eMMC doesn't fill up.
5. **Clips**: FLAC clips saved locally (temporary holding), pulled at scheduled intervals and deleted. *Why*: lossless but half the size of WAV, which matters on the small eMMC storage.
6. **Backups**: TBD
7. **Time**: chrony client syncs with NTP node via gateway. *Why*: stratum 1 source available from the gateway, which keeps detection times accurate and consistent.
8. **Telemetry**: TBD
9. **Dashboard**: TBD
10. **Internet**: TBD

## Hardware

| Item | Details |
|------|--------|
| Compute | Raspberry Pi CM4004016: 4 GB RAM, 16 GB eMMC, no wireless |
| Carrier | Waveshare CM4-NANO-B |
| Audio | Movo LV1 USB mic |
| Power | MLF AC Adapter 5V 3A |

## Data Flow

```text
  [USB mic]
      |
      v
+---------------------------+
| RAD node (CM4)            |
|  BirdNET-Go               |
|   +--> audio clips (eMMC) |
|   +--> local database     |
+---------------------------+
      ^
      |  scheduled pull (server starts every connection)
      |
+---------------------------+
| Homelab server            |
|   +--> main database      |
|   +--> clips stored on NAS|
+---------------------------+
```

---

**Navigate:** [RAD Home](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/tree/main) | [README.md](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/README.md) | **design.md** | [runbooks/01-CM4-provision](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/runbooks/01-CM4-provision.md) | [runbooks/02-birdnet-setup.md](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/runbooks/02-birdnet-setup.md)
