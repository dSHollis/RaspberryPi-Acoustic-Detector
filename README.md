# Raspberry Pi Acoustic Detector (RAD)

RAD is a custom-built Raspberry Pi Acoustic bird Detector that listens for birds, identifies them, and logs them. This is the second iteration of my bird detector build. The first was more of a proof-of-concept and was built on a Raspberry Pi 5 with 8GB of RAM. It ran for 89 days with zero downtime and recorded several bird species during spring migration for my area in FL. While I believe it was a success, it can be smaller and draw less power. This new version will use different hardware better suited for the job and offload data over my homelab network backbone instead of storing it locally on the device. The build and deployment process will be documented here for anyone to reproduce.    

## How it works (the plan)

A USB microphone feeds the RAD node (Raspberry Pi CM4) continuous audio. When BirdNET-Go detects a bird call, a short audio clip is saved. The detections are also logged locally on the RAD in a small database. RAD can only hold a small number of audio clips due to the size of the onboard storage (eMMC). A server node on the homelab reaches out to RAD on a schedule and copies the new clips and detection data (from the local database). Once copied, the clips are deleted from the RAD device and the local database is trimmed every 30 days. The server adds the detection data to a larger database and stores the associated clips on a NAS. RAD lives on an isolated IoT/edge VLAN. Detection data is pull-only from the homelab server, enforced by firewall rules.  

## Repo Organization

```text
RaspberryPi-Acoustic-Detector/
├── README.md
├── design.md           Design decisions, hardware, and data flow
├── runbooks/           Step-by-step procedures / builds
├── configs/            Config files (planned)
└── scripts/            Custom scripts (planned)
```

---

**Navigate:** [RAD Home](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/tree/main) | **README.md** | [design.md](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/design.md) | [runbooks/01-CM4-provision](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/runbooks/01-CM4-provision.md) | [runbooks/02-birdnet-setup.md](https://github.com/dSHollis/RaspberryPi-Acoustic-Detector/blob/main/runbooks/02-birdnet-setup.md)
