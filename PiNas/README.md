# Pi NAS

## Role
The NAS is the **storage plane** for the lab.

For milestone 01, it only needs to do three things well:

- receive telemetry
- receive photos and short videos
- hold project backups and notes

Do not turn it into a perfect forever NAS on day one. First make it a stable landing zone.

## Hardware Baseline
Your current direction is strong:

- Raspberry Pi 5 based NAS
- Radxa Penta SATA HAT
- up to 5 SATA SSDs
- 2.5Gb network environment
- custom 3D-printed case

Official hardware facts that matter:

- the Penta SATA HAT supports up to 5 drives
- it uses the Raspberry Pi 5 PCIe connection
- Radxa recommends `Raspberry Pi OS (64-bit)` for the Pi 5 bring-up flow
- Radxa's Pi 5 guide still installs the OS to microSD first, then enables PCIe for the HAT

## Important Constraint
**Treat the SATA drives as data drives first, not the Pi's boot plan.**

Reason:

- Raspberry Pi officially supports SD, USB mass storage, network, and NVMe boot modes
- a public Raspberry Pi firmware issue requesting SATA boot support was closed as `not planned`
- Radxa's own Pi 5 Penta HAT guide still starts from microSD

That means the low-risk choices are:

- temporary milestone boot: microSD
- better long-term boot: separate USB 3 SSD if you have one available

Inference:

With your current Pi 5 + Penta SATA HAT stack, I would not plan around "boot the NAS from one of the five internal SATA SSDs".

## Software Direction
For the **first milestone**, use the simplest stack that gets you to a working share quickly:

- `Raspberry Pi OS Lite 64-bit`
- `SSH`
- `Samba` for Windows-friendly shares
- optional `NFS` if you want Linux-to-Linux speed later

I would **not** start with OpenMediaVault for milestone 01.

Why:

- OMV can absolutely be part of the final NAS direction
- but OMV's current docs say Raspberry Pi OS installation only partially works
- OMV is better treated as a later hardening step on a dedicated Debian install, not the fastest path to your first triad demo

## Phase Plan
### Phase 1 - Bench Bring-Up
- boot from microSD
- install one SATA SSD only
- create one network share: `telemetry_drop`
- verify Pironman can write to it

### Phase 2 - Stability
- add a second SSD
- validate power, temperatures, and sustained writes
- add `raw_video` and `project_backups` shares

### Phase 3 - Production Layout
- only after the case, fans, and power path are proven
- decide whether you want:
  - mirrored pair first
  - or full 5-drive software RAID later

## Recommended Share Layout
- `telemetry_drop`
- `raw_video`
- `build_photos`
- `cad_models`
- `project_backups`

## Power And Case Notes
- Do not use multiple power methods at once on the Penta HAT.
- If you need the eSATA interface, use the HAT's `12V` or ATX/SFX path.
- Radxa's examples show many community cases using an `80mm` fan class. Measure your Noctua fans exactly before designing around them.
- Prioritize airflow, cable access, and serviceability over making the case tiny.

## First-Milestone Success Criteria
- one share mounted from Pironman
- one PiCrab run stored successfully
- no undervoltage or thermal drama during the run
- enough structure that future video and telemetry can land in predictable folders

## References
- https://docs.radxa.com/en/accessories/storage/penta-sata-hat
- https://docs.radxa.com/en/accessories/storage/penta-sata-hat/penta-for-rpi5
- https://dl.radxa.com/accessories/sata-hat/penta/radxa_penta_sata_hat_product_brief.pdf
- https://github.com/raspberrypi/firmware/issues/1653
- https://www.raspberrypi.com/documentation/hardware/raspberrypi/bootmodes/raspberry-pi-5.html
- https://docs.openmediavault.org/en/stable/installation/on_debian.html
- https://docs.openmediavault.org/en/8.x/releases.html
