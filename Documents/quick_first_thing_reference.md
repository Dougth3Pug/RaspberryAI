# Quick First Thing Reference

Use this when a Pi has just been flashed and you need the shortest path to first useful access.

## Lab Standard

- Use Raspberry Pi Imager for every clean rebuild.
- Preconfigure hostname, user, network, locale, timezone, and SSH while flashing.
- Prefer SSH key auth when possible.
- Do not rely on memory for vendor commands. Keep the rebuild path here.

## Hostname Pattern

- `pironman`
- `pinas`
- `picrab-01`
- `pidog-01`
- `ai-node-01`

## Fresh Flash Baseline

1. Open Raspberry Pi Imager.
2. Select the correct device and OS for the role.
3. In Customisation, set:
   - hostname
   - username
   - password or SSH key
   - Wi-Fi if not using Ethernet
   - timezone and locale
   - `Enable SSH`
4. Flash the media and boot the Pi.
5. Connect over SSH:

```bash
ssh <user>@<hostname>.local
```

6. Update the system:

```bash
sudo apt update
sudo apt full-upgrade -y
```

7. Install Git if needed:

```bash
sudo apt install git -y
```

8. Clone this repo after it is published:

```bash
git clone <repo-url> ~/RaspberryAI
```

## Role First Actions

### Pironman

- Base OS: `Raspberry Pi OS Desktop 64-bit (Trixie)`
- First goal: get SunFounder control working, then calm the fan behavior
- Recommended first fan setting:

```bash
sudo pironman5 -gm 4
sudo systemctl restart pironman5.service
```

- If thermals are too high, move to balanced:

```bash
sudo pironman5 -gm 3
sudo systemctl restart pironman5.service
```

- Verify:

```bash
sudo systemctl status pironman5.service
```

- Full notes:
  - [Pironman README](../Pironman/README.md)
  - [Pironman SSD Boot Plan](../Pironman/ssd_boot_plan.md)

### PiNas

- Base OS: `Raspberry Pi OS Lite 64-bit`
- First goal: get one stable share online before expanding storage
- Start simple:
  - boot from microSD first
  - add one SATA SSD
  - create one share
- Full notes:
  - [PiNas README](../PiNas/README.md)

### PiCrab

- Base OS: use the vendor-supported image or the simplest Raspberry Pi OS build that supports the kit
- First goal: one repeatable mission plus one upload path to PiNas
- Full notes:
  - [PiCrab README](../PiCrab/README.md)

### PiDog

- Not a first-target rebuild
- Only start after Pironman, PiNas, and PiCrab are stable
- Full notes:
  - [PiDog README](../PiDog/README.md)

### AI Node 01

- Not a first-target rebuild
- Only start after the triad path is working end-to-end
- Full notes:
  - [AI Node 01 Future Plans](../AI_node_01_FuturePlans/README.md)

## Recovery Rule

If you are rebuilding in a hurry, first get:

1. remote access
2. role identity
3. storage or mission path
4. one proof-of-life verification

Everything else is second pass work.

## Sources

- SunFounder Pironman 5 control commands:
  - https://docs.sunfounder.com/projects/pironman5/en/latest/pironman5/control/control_with_commands.html
- SunFounder Pironman 5 OS install overview:
  - https://docs.sunfounder.com/projects/pironman5/en/latest/pironman5_max/install/install_raspberry_os.html
- Raspberry Pi remote access documentation:
  - https://www.raspberrypi.com/documentation/computers/remote-access.html
- Raspberry Pi getting started and Imager customisation:
  - https://www.raspberrypi.com/documentation/computers/getting-started.html
