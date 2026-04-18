# Milestone 01 - PiCrab + Pironman + PiNas

## Objective
Deliver a clean first demo where:

- `Pironman` is the operator console and mission controller.
- `PiCrab` performs a repeatable physical behavior.
- `PiNas` stores the run data, media, and logs.

This is the first milestone because it proves the lab is becoming a connected system instead of three unrelated Raspberry Pi projects.

## Ranked Work Order
1. **Stabilize Pironman first**
   - Move it to SSD boot.
   - Verify remote admin, OLED, fans, RGB, and dashboard.
   - Make it the machine you trust to launch, monitor, and debug the other two systems.
2. **Bring PiCrab to a known-good local state**
   - Finish assembly.
   - Calibrate servos.
   - Prove one scripted movement routine works reliably before networking it.
3. **Stand up PiNas as a landing zone**
   - Expose one simple share for telemetry and raw media.
   - Keep the first version boring and stable.
4. **Run one end-to-end mission**
   - Launch from Pironman.
   - Execute on PiCrab.
   - Store results on PiNas.

## First Demo Mission
**Mission name:** `patrol-01`

**Flow**

1. Start the mission from Pironman.
2. PiCrab performs a short movement sequence such as `stand -> walk -> obstacle check -> pose`.
3. PiCrab records basic telemetry and at least one photo or short clip.
4. PiCrab uploads the data to PiNas.
5. Pironman confirms the run status and shows where the artifacts landed.

## Minimum Data Contract
- `run_id`
- `timestamp`
- `source_pi`
- `mission_name`
- `action`
- `result`
- `sensor_snapshot`
- `media_filename`
- `notes`

## Recommended Folder-Level Definition Of Done
- `Pironman`: boots from SSD and can supervise the mission.
- `PiCrab`: can execute one repeatable mission script.
- `PiNas`: can receive and retain telemetry/media from the mission.

## Next Milestone After This
After `patrol-01` works, the next iteration should be vision-assisted behavior:

- object or color trigger on PiCrab
- mission decision shown on Pironman
- evidence and run summary stored on PiNas
