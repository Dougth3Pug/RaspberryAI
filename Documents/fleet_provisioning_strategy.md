# Fleet Provisioning Strategy

## Recommendation

Use one central repository as the source of truth for rebuilds. Do not try to store the full rebuild logic separately on every SD card.

## Why

- one place to update instructions
- easy GitHub access from a phone, laptop, or another Pi
- less image drift
- easier to version role-specific setup steps
- easier to add backup and recovery notes over time

## Best Operating Model

Use a two-layer recovery model.

### Layer 1: Clean Rebuild Path

Use this when you want a predictable rebuild from scratch.

1. Flash a stock supported OS.
2. Apply Raspberry Pi Imager customisation during flashing.
3. Boot and connect with SSH.
4. Pull this repo.
5. Run the role-specific checklist or installer script.

This should be your default long-term method.

### Layer 2: Fast Restore Path

Use this when you need speed.

1. Keep a known-good image backup for each stable role.
2. Reflash from that image.
3. Run only the delta steps that changed since the snapshot.

This should be your backup plan, not your only plan.

## Access Recommendation

Use three access locations for the same material.

### Primary

GitHub repository with a strong root `README.md`.

Why:

- fastest way to view instructions anywhere
- natural home for future scripts
- works from phone, PC, or another Pi

### Secondary

Local working copy on your main Windows machine.

Why:

- available even if the lab network is down
- easy place to edit docs before pushing changes

### Tertiary

Mirror copy on PiNas once PiNas is stable.

Why:

- gives you an in-lab backup
- supports recovery if your main PC is unavailable

## What Not To Do

Do not make "copy the docs onto every new SD card by hand" part of the standard process.

Reason:

- it adds work every time
- it creates stale copies
- it hides which copy is current

Instead, keep the flashed image lean and pull the current repo after first boot.

## Recommended Repo Shape

```text
RaspberryAI/
  README.md
  Documents/
    quick_first_thing_reference.md
    fleet_provisioning_strategy.md
  bootstrap/
    common/
    pironman/
    pinas/
    picrab/
    pidog/
    ai-node/
  configs/
    hostnames/
    ssh/
    shares/
```

## What I Recommend Building Next

1. Publish this folder as a GitHub repo.
2. Add the first real bootstrap scripts for `pironman` and `pinas`.
3. Store hostnames, share names, package lists, and post-flash checks in versioned files.
4. After each role is stable, capture one known-good image backup.
5. Keep credentials and secrets outside the repo, but keep the instructions for restoring them inside the repo.

## What The Installer Step Should Become

The ideal repeated rebuild flow is one command after SSH access:

```bash
git clone <repo-url> ~/RaspberryAI
cd ~/RaspberryAI
./bootstrap/<role>/install.sh
```

That is the right balance between speed and maintainability.

## Decision

If you want the fewest repeated manual steps, use:

- GitHub for documentation and scripts
- Raspberry Pi Imager customisation for first-boot basics
- one role-specific install script after first login
- known-good image backups as the fallback

That gives you a durable system for Pironman now, PiNas next, and future robot or AI nodes later.
