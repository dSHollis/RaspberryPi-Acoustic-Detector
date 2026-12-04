# RaspberryPi Acoustic Detector (RAD)

RAD is a custom-built Raspberry Pi Acoustic bird Detector that listens for birds, identifies them, and logs them. This is the second iteration of my bird detector build. The first was more of a proof-of-concept and was built on a Raspberry Pi 5 with 8GB of RAM. It ran for 89 days with zero downtime and recorded several bird species during spring migration for my area in FL. While I believe it was a success, it can be smaller and draw less power. This new version will use different hardware better suited for the job and offload data over my homelab network backbone instead of storing it locally on the device. The build and deployment process will be documented here for anyone to reproduce.    

## How it works (the plan)

A USB microphone feeds the RAD node (Raspberry Pi CM4) continuous audio. When BirdNET-Go detects a bird call, a short audio clip is saved. The detections are also logged locally on the RAD in a small database. RAD can only hold a small number of audio clips due to the size of the onboard storage (eMMC). A server node on the homelab reaches out to RAD on a schedule and copies the new clips and detection data (from the local database). Once copied, the clips are deleted from the RAD device and the local database is trimmed every 30 days. The server adds the detection data to a larger database and stores the associated clips on a NAS. RAD never sends any data to the homelab on its own since it's isolated on its own network segment, and the firewall blocks it from reaching other devices. 

## Repo Organization

```text
RaspberryPi-Acoustic-Detector/
├── README.md
├── data_flow.md        Diagrams of how detections move from RAD to the homelab
├── decisions.md        Key design decisions and why
├── runbooks/           Step-by-step procedures / builds
├── configs/            Config files
└── scripts/            Custom scripts
```
