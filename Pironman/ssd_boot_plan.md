# Pironman SSD Boot Plan

## Target State
The Pironman boots from its NVMe SSD and the microSD card becomes optional recovery media instead of the main system disk.

## Recommended Path
If the current microSD install is messy or experimental, do a **fresh NVMe install** of Raspberry Pi OS Trixie 64-bit.

If the current system is already configured the way you want, **copy the SD image to NVMe** and then switch boot order.

## Execution Sequence
1. **Confirm the OS is supported**
   - Prefer `Raspberry Pi OS Trixie 64-bit`
2. **Check the NVMe hardware path**
   - reseat the FPC cable
   - confirm the SSD is secured
   - boot from microSD once and check that Linux sees the drive
3. **Enable PCIe**
   - edit `/boot/firmware/config.txt`
   - add `dtparam=nvme`
   - reboot
4. **Do not force Gen 3 until Gen 2 is stable**
   - optional later line: `dtparam=pciex1_gen=3`
5. **Install or copy the OS to NVMe**
   - use Raspberry Pi Imager if you can attach the SSD directly to another machine
   - otherwise use the SunFounder copy flow from SD to NVMe
6. **Switch boot order**
   - run `sudo raspi-config`
   - go to `Advanced Options -> Boot Order`
   - choose `NVMe/USB boot`
   - reboot
7. **Set clean power-off behavior**
   - edit EEPROM settings with `sudo rpi-eeprom-config -e`
   - ensure `POWER_OFF_ON_HALT=1`
8. **Install or refresh the Pironman software**
   - `sudo apt-get update`
   - `sudo apt-get install git python3 python3-pip python3-setuptools -y`
   - `cd ~`
   - `git clone -b nas https://github.com/sunfounder/pironman5.git`
   - `cd ~/pironman5`
   - `sudo python3 install.py`
   - `sudo systemctl restart pironman5.service`

## Verification Commands
- `ls -l /dev/nvme*`
- `lsblk`
- `findmnt /`
- `sudo systemctl status pironman5.service`
- `cat /opt/pironman5/log`

## Functional Checks
- OLED shows CPU, RAM, disk, temp, and IP
- dashboard loads if enabled
- RGB LEDs respond
- side fans respond to mode changes
- system still shuts down cleanly from the power button

## Useful Pironman Commands
- `sudo pironman5 -re true`
- `sudo pironman5 -rc fe1a1a`
- `sudo pironman5 -rb 100`
- `sudo pironman5 -rs breathing`
- `sudo pironman5 -gm 3`

## Notes
- SunFounder documents the NVMe path as certified for PCIe Gen 2.0 and says Gen 3.0 can be forced, but Gen 3 should be treated as an optimization step, not a starting point.
- If the NVMe PIP power LED is on and the activity LED is not blinking, treat that as an SSD detection problem first, not a software problem.

## References
- https://docs.sunfounder.com/projects/pironman5/en/latest/pironman5/install/copy_sd_to_nvme_rpi.html
- https://docs.sunfounder.com/projects/pironman5/en/latest/pironman5/faq.html
- https://docs.sunfounder.com/projects/pironman5/en/latest/pironman5/control/control_with_commands.html
- https://www.raspberrypi.com/documentation/accessories/m2-hat-plus.html
- https://www.raspberrypi.com/documentation/hardware/raspberrypi/bootmodes/raspberry-pi-5.html
