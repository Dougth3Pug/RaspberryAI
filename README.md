# RaspberryAI

This repository should be the single source of truth for rebuilding and reconfiguring the Raspberry Pi lab.

## Start Here

- [Quick First Thing Reference](Documents/quick_first_thing_reference.md)
- [Fleet Provisioning Strategy](Documents/fleet_provisioning_strategy.md)
- [Project Master Plan](pi_projects_master_plan.md)

## Current Role Notes

- [Pironman](Pironman/README.md)
- [Pironman SSD Boot Plan](Pironman/ssd_boot_plan.md)
- [PiNas](PiNas/README.md)
- [PiCrab](PiCrab/README.md)
- [PiDog](PiDog/README.md)
- [AI Node 01 Future Plans](AI_node_01_FuturePlans/README.md)

## Intent

The goal is not just to store notes. The goal is to make every fresh Pi rebuild follow the same pattern:

1. Flash the correct base OS with Raspberry Pi Imager.
2. Preconfigure hostname, network, user, and SSH during imaging.
3. Boot the Pi and connect remotely.
4. Pull this repo.
5. Run the role-specific bring-up steps or installer script.

That keeps the source of truth in one place and avoids copying full instructions onto every SD card image.
