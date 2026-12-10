```text
==================================================
 02-birdnet-setup.md
 Node: RAD
 Path: runbooks/02-birdnet-setup.md
 Backup: N/A
 Purpose: Take provisioned CM4 + CM4-NANO-B to a working, self-restarting bird detector
 Depends on: 01-CM4-provision.md completion and verify pass
 Last Updated: 2026-12-09
==================================================
```

# Runbook 02: BirdNET-Go Setup

## Goal

Install and configure the mic, get BirdNET-Go running as a systemd service, get test detections landing in SQLite, clip capacity capped, and logs kept in the RAM.

## Phase 1: Logs in RAM (journald) & download Packages

1. edit journald config: under `[Journal]` edit `Storage=volatile` to keep the logs in the RAM only and reduce eMMC writes, and `RuntimeMaxUse=50M` to keep it capped.

>**NOTE:** restricting the logs to the RAM and capping the allocation are not required but decisions I made to protect the 16 GB eMMC , see [design.md](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/design.md)

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
sudo nano /etc/systemd/journald.conf.d/10-detector.conf
```

>**NOTE:** This is what the `10-detector.conf` should look like.
```ini
[Journal]
Storage=volatile
RuntimeMaxUse=50M
```

2. save, restart systemd-journald, and confirm

```bash
sudo systemctl restart systemd-journald
journalctl --header | grep -i "file path"     # should say "/run/log/journal/" for RAM, and not "/var/log/journal" for storage
```

3. Install only required packages (alsa-utils and sqlite3)

```bash
sudo apt update
sudo apt install -y alsa-utils sqlite3
```

## Phase 2: Microphone setup & Testing

4. Plug in USB-A mic and list the device

>**NOTES:** we're looking for the card number and device name ("card 0: Microphone [UAC 1.0 Microphone]")

```bash
arecord -l
```

5. Record a test with the mic using the BirdNET-Go specs (48 kHz, mono, 16-bit)

```bash
arecord -D plughw:0,0 -f S16_LE -r 48000 -c 1 -d 5 -V mono /tmp/test.wav
```
>**NOTE:** My results from the `arecord -l` were "card 0: Microphone [UAC 1.0 Microphone], device 0: USB Audio [USB Audio]" so I used 0 for card and 0 for the device in `plughw:0,0`. Also if the meter barely moves or hits 100% on your test, adjust with `alsamixer -c 0` (again 0 for the card number).

6. Delete the test if successful

```bash
rm /tmp/test.wav
```

## Phase 3: Installing BirdNET-Go & Data Directory

7. Download the newest release tag from https://github.com/tphakala/birdnet-go/releases, and its checksums.
>**NOTE:** The most up-to-date version at the time of this build and the one used is 20261122.
```bash
cd /tmp
curl -LO https://github.com/tphakala/birdnet-go/releases/download/20261122/birdnet-go-linux-arm64-20261122.tar.gz
curl -LO https://github.com/tphakala/birdnet-go/releases/download/20261122/checksums.txt
sha256sum -c --ignore-missing checksums.txt
```

8. Install the libs and the binary (steps from the tarball's own README).

```bash
mkdir bng && tar -xzf birdnet-go-linux-arm64-20261122.tar.gz -C bng && cd bng
sudo rm -f /usr/local/lib/libonnxruntime.so        # avoids writing into an older versioned file on upgrades
sudo cp libonnxruntime.so libtensorflowlite_c.so /usr/local/lib/
sudo ldconfig
sudo cp birdnet-go /usr/local/bin/
```

9. Check it links and runs.

```bash
ldd /usr/local/bin/birdnet-go | grep "not found"     # no output = all libraries found
birdnet-go --help                                    # prints the command list (serve, benchmark, ...)
```

10. Delete the download & checksum

```bash
cd ~ && rm -rf /tmp/bng /tmp/birdnet-go-linux-arm64-*.tar.gz /tmp/checksums.txt
```

## Phase 4: System Configuration & systemd Service

11. Create the directory for the data

```bash
sudo mkdir -p /var/lib/birdnet-go
sudo chown <USER>:<USER> /var/lib/birdnet-go
groups           # <USER> must be in "audio" group
```
>**NOTE:** Be sure to replace `<USER>` with the username of your system.

12. First run in the foreground. It writes a default config and downloads the model. Stop it with Ctrl-C, after the log shows the web server started.

```bash
cd /var/lib/birdnet-go && birdnet-go serve
```

13. Confirm the config.yaml was written to `~/.config/birdnet-go/config.yaml`.

```bash
ls -l ~/.config/birdnet-go/ /var/lib/birdnet-go/
```

14. Adjust configuration for my setup

```bash
chmod 600 ~/.config/birdnet-go/config.yaml
nano ~/.config/birdnet-go/config.yaml
```

>**NOTES:** These are the adjustments I made for my system setup. By default BirdNET-Go writes logs to disk and logs for each internal module, I disabled these below to stop BirdNET-Go from continuously updating logs in the eMMC storage. The main logging goes to the RAM now (see Phase 1, steps 1 & 2). Also replace `<LAT>` & `<LON>` with your rounded coordinates for your location. 

```yaml
logging:
  file_output:
    enabled: false            # journal only
  modules:
    access: { enabled: false }
    analysis: { enabled: false }
    analysis.processor: { enabled: false }
    api: { enabled: false }
    audio: { enabled: false }
    audio.ffmpeg: { enabled: false }
    audiocore: { enabled: false }
    auth: { enabled: false }
    backup: { enabled: false }
    birdnet: { enabled: false }
    birdweather: { enabled: false }
    config: { enabled: false }
    datastore: { enabled: false }
    diskmanager: { enabled: false }
    events: { enabled: false }
    imageprovider: { enabled: false }
    monitor: { enabled: false }
    notifications: { enabled: false }
    securefs: { enabled: false }
    security: { enabled: false }
    spectrogram: { enabled: false }
    spectrogram.prerenderer: { enabled: false }
    support: { enabled: false }
    telemetry: { enabled: false }
    weather: { enabled: false }

main:
  name: RAD

birdnet:
  latitude: <LAT>                # rounded to mask exact location
  longitude: <LON>               # rounded to mask exact location
  threshold: 0.8                 # my preference

realtime:
  audio:
    sources:
      - name: USB mic
        device: "UAC 1.0 Microphone"   # from arecord -l
        gain: 0
    export:
      enabled: true
      path: /var/lib/birdnet-go/clips/
      type: flac
      retention:
        policy: usage
        maxusage: 70%            # percent of the WHOLE eMMC, not the folder
        minclips: 10
  birdweather:
    enabled: false               # to be enabled at a later date

output:
  sqlite:
    enabled: true
    path: /var/lib/birdnet-go/birdnet.db
```

15. Create the service (adapted from the template in BirdNET-Go's tarball README: runs as <USER>, always restarts).

```bash
sudo nano /etc/systemd/system/birdnet-go.service
```

>**NOTE:** Be sure to replace `<USER>` with the username of your system in the service config below.
```ini
[Unit]
Description=BirdNET-Go
After=network-online.target sound.target
Wants=network-online.target

[Service]
Type=simple
User=<USER>
Group=<USER>
WorkingDirectory=/var/lib/birdnet-go
ExecStart=/usr/local/bin/birdnet-go serve
Restart=always
RestartSec=15

[Install]
WantedBy=multi-user.target
```

16. Start the service and watch the log.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now birdnet-go
systemctl status birdnet-go --no-pager
journalctl -u birdnet-go -f            # Ctrl-C to stop watching
```

17. Check the watchdog device.

```bash
ls /dev/watchdog*
```

>**NOTE:** if nothing is listed, edit `/boot/firmware/config.txt`, add `dtparam=watchdog=on` under `[all]`, and then reboot

18. Turn watchdog on in systemd with a drop-in file and then reboot.
>**NOTE:** Watchdog reboots the Pi on its own if the OS freezes.

```bash
sudo mkdir -p /etc/systemd/system.conf.d
sudo nano /etc/systemd/system.conf.d/10-watchdog.conf
```

```ini
[Manager]
RuntimeWatchdogSec=10s
```

```bash
sudo reboot
```

## Phase 5: Testing & verify

19. Test the whole system.
>**NOTE:** `birdnet-go benchmark` measures how long the CM4 takes to analyze one 3-sec chunk of audio. It uses a standard engine and an ARM-optimized library.
```bash
sudo systemctl stop birdnet-go && birdnet-go benchmark      # inference speed check
sudo systemctl start birdnet-go
```
>**NOTE:** `birdnet-go benchmark` results were 255ms for the standard and 189ms for the XNNPACK.

>**NOTE:** once the system is running again, play a bird call clip near the mic to test

```bash
journalctl -u birdnet-go -f
sqlite3 /var/lib/birdnet-go/birdnet.db ".tables"        # table name can differ by version
```

20. Clear test data before going live.
```bash
sudo systemctl stop birdnet-go
rm -f /var/lib/birdnet-go/birdnet.db*        # the * also catches the -wal/-shm side files
rm -rf /var/lib/birdnet-go/clips/*
sudo systemctl start birdnet-go
systemctl status birdnet-go --no-pager       # active (running)
ls /var/lib/birdnet-go                       # birdnet.db is back, clips/ is empty
```

21. Reboot & Verify
```bash
sudo reboot
# after it's back up:
systemctl is-enabled birdnet-go && systemctl is-active birdnet-go   # enabled / active
ls /var/lib/birdnet-go                                              # birdnet.db, clips/, and no logs/
journalctl --header | grep -i "file path"                           # /run/log/journal (RAM)
ls -R /var/lib/birdnet-go/clips | grep -c "\.flac"                  # expecting 0 detections
```



>**NOTES:** Additional things I verified, service survives a reboot and a power pull with no manual steps, detections in the database and FLAC clips on disk, web UI loads at `http://detector.local:8080` from the home network, and I ran a 24-hour soak (no restarts, `systemctl show birdnet-go -p NRestarts` = 0 and throttled=0x0).

>**NOTE:** Lastly, copied and removed the personal configs (no coordinates, no tokens) and added it to my [configs/](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/tree/main/configs).



---

**Navigate:** [RAD Home](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/tree/main) | [README.md](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/README.md) | [design.md](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/design.md) | [runbooks/01-CM4-provision](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/runbooks/01-CM4-provision.md) | **runbooks/02-birdnet-setup.md**

