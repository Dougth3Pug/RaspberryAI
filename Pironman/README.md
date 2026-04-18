# Pironman 5

## Role
The Pironman is the **control plane** of the lab.

It should be the system you use to:

- manage the other Pis
- launch repeatable missions
- monitor health and status
- review logs and recorded runs
- act as the visible operator console for content

## Current Recommendation
Use **Raspberry Pi OS Trixie 64-bit** as the main baseline and move the system to **NVMe SSD boot**.

Why this is the right default:

- SunFounder still centers the Pironman 5 setup flow on Raspberry Pi OS.
- SunFounder's current compatibility matrix explicitly marks `Raspberry Pi OS Desktop - Trixie (64 bit)` as compatible.
- The same compatibility list also marks `Raspberry Pi OS lite - Trixie (64 bit)` as compatible if you want a server-style build.
- For your use case, the Desktop build is better because this machine is both a workstation and a demo/control surface.

## Supported OS Notes
The SunFounder compatibility list currently shows support for these operating systems:

- Raspberry Pi OS Desktop - Trixie (64 bit), release date `2025-10-01`
- Raspberry Pi OS lite - Trixie (64 bit), release date `2025-10-01`
- Ubuntu Desktop 25.04 LTS (64 bit), release date `2025-04-17`
- Ubuntu Server 25.04 LTS (64 bit), release date `2025-04-17`
- Ubuntu Desktop 25.10 (64 bit), release date `2025-10-09`
- Ubuntu Server 25.10 (64 bit), release date `2025-10-09`
- Kali Linux, release date `2025-09-18`
- Home Assistant OS 16.3, release date `2025-11-04`
- Homebridge bookworm (64 bit), release date `2025-07-16`
- Umbrel OS 1.5, release date `2025-11-05`

My recommendation is still to start with **Raspberry Pi OS Trixie 64-bit**. It gives you the cleanest path for SunFounder support, SSD boot, and day-to-day admin work.

## First-Milestone Responsibilities
For milestone 01, the Pironman should do five things only:

1. Act as the operator machine.
2. Provide the main SSH/web control surface.
3. Store the mission scripts that trigger PiCrab behavior.
4. Validate that PiNas received the mission data.
5. Capture content: screenshots, status pages, notes, and demo narration cues.

## Best Projects For This Machine
These are the best-fit Pironman projects for your lab right now:

1. **Mission Control Dashboard**
   - one page showing PiCrab status, NAS status, and recent runs
2. **Fleet Admin Node**
   - SSH jump box, scripts, config backups, and update runner for all Pis
3. **Mission Launcher**
   - trigger named routines like `patrol-01`, `record-01`, `vision-01`
4. **Run Review Station**
   - browse photos, clips, logs, and notes after every experiment
5. **YouTube Ops Station**
   - script notes, timelapse control, shot checklist, and publish backlog

## Immediate Checklist
- move root system to SSD
- verify SunFounder service and dashboard
- confirm OLED, RGB, and both fan paths are working
- set a clean hostname and SSH access
- create a project repo or scripts directory for mission launchers
- make Pironman the system that knows where the NAS shares live

## References
- https://docs.sunfounder.com/projects/pironman5/en/latest/pironman5/faq.html
- https://docs.sunfounder.com/projects/pironman5/en/latest/pironman5/install/copy_sd_to_nvme_rpi.html
- https://docs.sunfounder.com/projects/pironman5/en/latest/pironman5/control/control_with_commands.html
- https://www.raspberrypi.com/documentation/hardware/raspberrypi/bootmodes/raspberry-pi-5.html
