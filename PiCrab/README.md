# PiCrab

## Working Assumption
This folder is for your SunFounder quadruped/crab-style robotics build that you will assemble physically.

The first milestone does **not** need advanced AI. It needs one dependable, repeatable, networked behavior.

## Role In Milestone 01
PiCrab is the **edge robot** in the first real lab demo.

Its job is simple:

- receive a mission
- perform a movement routine
- capture basic data
- push that data to the NAS

## First Demo Mission
**Mission:** `patrol-01`

Suggested routine:

1. stand up
2. walk forward for a fixed count
3. pause and read obstacle/distance sensor
4. capture one image or short clip
5. return to a neutral pose
6. upload logs and media to PiNas

## First Software Requirements
- servo calibration completed
- one local Python mission script
- a simple telemetry log written as JSON or CSV
- network upload path to the NAS
- clear success/fail output visible from Pironman

## Best Early Behaviors
1. `walk_line`
2. `walk_square`
3. `obstacle_probe`
4. `photo_on_stop`
5. `pose_for_camera`

## Why This Is The Right First Robotics Milestone
- It mixes hardware, software, and networking.
- It gives you content: assembly, first movement, first remote launch, first uploaded evidence.
- It creates the exact pattern you will reuse later on PiDog: command, act, sense, log, upload, review.

## Content Beats For YouTube
- assembly timelapse
- first successful stand
- first movement after calibration
- first networked mission launched from another Pi
- first run review from the NAS

## Useful Official Features To Lean On
The current SunFounder PiCrawler material shows support for:

- Python control
- calibration
- keyboard control
- obstacle avoidance
- computer vision
- video recording

That is more than enough for milestone 01. Do not start with the GPT/LLM angle.

## References
- https://www.sunfounder.com/products/picrawler-robot-kit
- https://docs.sunfounder.com/projects/pi-crawler/es/latest/
