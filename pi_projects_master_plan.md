# Doug's Raspberry Pi Project Master Plan

## Purpose
This document organizes the four connected Raspberry Pi and SBC projects in the order they should be built and matured:

1. **Pironman 5**
2. **Pi NAS**
3. **AI Cluster**
4. **Dog Robotics Program**

That order is intentional. The first three projects create the control, storage, and compute foundation. The Dog program comes last because it is the most complex project and will benefit from everything learned and built earlier.

---

## 1. Program Order

| Order | Project | Primary Role | Why It Comes In This Position |
|---|---|---|---|
| 1 | Pironman 5 | Command node and main Raspberry Pi workstation | Fastest way to establish a stable dashboard, remote management, and a central control point |
| 2 | Pi NAS | Storage and support infrastructure | Gives the lab backups, shared files, logs, media, and project storage |
| 3 | AI Cluster | Future compute tier | Adds scalable inference and backend services once control and storage are stable |
| 4 | Dog Robotics Program | Flagship robotics platform | Depends on robotics practice, supporting infrastructure, and several rounds of iteration |

---

## 2. Project Profiles

### 2.1 Pironman 5

#### Main concept
The Pironman 5 is the first project because it should become the polished command node for the rest of the lab.

#### Best-fit uses
- main Raspberry Pi workstation
- remote dashboard and control center
- SSH jump box
- admin node for the NAS, AI systems, and robotics devices
- central web UI and lightweight automation scripts

#### Hardware and topics already discussed
- Pironman 5 / Pironman 5 Max
- SunFounder dashboard
- fan control
- RGB control
- touchscreen integration
- remote usability

#### Success criteria
- stable dashboard access
- reliable remote administration workflow
- validated fan and RGB control
- clean baseline for scripts, monitoring, and orchestration

#### What it should not become
- the main storage array host
- the heavy AI inference box
- the only machine responsible for the whole lab

---

### 2.2 Pi NAS

#### Main concept
The Pi NAS is the infrastructure box for storage, backups, media, logs, and shared project files.

#### Best-fit uses
- personal file storage
- backups
- media library
- code and documentation archive
- robot footage and telemetry storage
- model and dataset storage
- lightweight self-hosted support services

#### Hardware and topics already discussed
- Raspberry Pi-based NAS build
- separation of OS storage from data storage
- Quad SATA HAT
- 4 x 2.5-inch SATA SSDs
- U2500 M.2 NVMe SSD path for OS / boot / cache
- 2.5G Ethernet adapter

#### Recommended architectural direction
- keep the OS and service storage separate from the main data array
- use SATA SSDs for bulk storage
- use faster storage for the OS and core services if the configuration is stable

#### Success criteria
- final storage layout selected
- stable boot drive strategy
- validated networking and thermals
- reliable file shares and backup jobs

#### What it should not become
- the robot brain
- the heavy compute node
- a system overloaded with unrelated responsibilities

---

### 2.3 AI Cluster

#### Main concept
The AI Cluster is the future compute tier. It may start as a single stronger node and later expand into a multi-node lab.

#### Best-fit uses
- model serving
- computer vision backends
- indexing and search
- local APIs
- distributed experimentation
- containerized backend services

#### Hardware and topics already discussed
- Raspberry Pi cluster concepts
- Radxa cluster concepts
- switch-connected multi-node setups
- PoE considerations
- possible mini-ITX or small x86 alternatives
- Pi as a controller while stronger nodes handle compute

#### Success criteria
- clear first-node design
- defined role in the lab architecture
- reliable service hosting for AI-assisted features
- clean network integration with the Pironman and NAS

#### What it should not become
- the only control node
- a mobile robotics platform
- a simple file server if that is already covered by the NAS

---

### 2.4 Dog Robotics Program

#### Main concept
The Dog project is not a single build. It is a multi-phase robotics program that starts with learning platforms and advances through several iterations toward a much more capable robot dog.

#### Why it is last in the order
This will likely be the most complex project in the entire lab. It combines mechanics, power delivery, servos, control software, sensors, networking, AI-assisted behaviors, and likely custom electronics. It should benefit from:

- lessons learned from earlier robotics practice
- a stable control node on the Pironman
- storage and logging support from the NAS
- offloaded AI services from the AI Cluster

#### End-state goals
The long-term robot dog should be able to:

- walk
- run
- jump
- detect when someone is approaching (Both listening and IR Sensors)
- detect when it is being petted (Physical Sensor)
- capture videofeed and detect people and objects of interest (camera + AI)
- communicate with the other Pi devices WiFi
- act as a smart assistant

#### Long-term build expectations
- several hardware iterations
- larger servos in later versions
- a custom PCB in later phases
- purchase and use of a 3D printer for this project

---

## 3. Dog Phased Roadmap

### Phase 1 - SunFounder Crab Kit

#### Goal
Use the Crab kit as the first robotics build so you can get hands-on experience with assembly, motion, calibration, power, and troubleshooting before attempting a dog platform.

#### Why this phase exists
- lower risk than starting with the full dog immediately
- good way to learn robotics fundamentals
- helps build intuition for motion systems and debugging

#### Expected outcomes
- complete the Crab kit build
- learn servo setup and calibration
- practice motion control and basic behavior tuning
- get comfortable with robotics assembly and diagnostics

---

### Phase 2 - Microdog Prototype

#### Goal
Build a smaller robot dog using 9G servos as the first dog-specific prototype.

#### Focus areas
- dog-style leg geometry
- gait experimentation
- control logic for a quadruped form factor
- lightweight power and wiring lessons

#### Expected outcomes
- first dog body prototype
- initial walking behavior
- first round of stability and motion tuning
- clearer requirements for later versions

---

### Phase 3 - Iterative Dog Improvements

#### Goal
Use one or more follow-on iterations to improve the dog platform before committing to a larger final version.

#### Likely work in this phase
- improve gait stability and speed
- expand sensor integration
- add approach detection
- add petting detection
- improve remote control and telemetry
- add communication with the Pironman, NAS, and AI systems
- introduce smarter assistant-style behaviors

#### Notes
This phase may repeat multiple times. It is intentionally iterative rather than fixed to a single build.

---

### Phase 4 - Full Robot Dog Platform

#### Goal
Build the larger, more capable dog using stronger servos and more mature mechanical and electrical design.

#### Expected characteristics
- larger servos
- stronger body and leg design
- custom PCB work
- 3D-printed mechanical parts
- expanded sensors and interaction features
- full integration with the rest of the lab

#### Target capabilities
- walk, run, and jump
- detect nearby people or motion
- detect petting or touch interaction
- act as a connected smart assistant
- use external services from the NAS and AI Cluster when helpful

---

## 4. System Roles and Integration

| System | Role In The Stack | Core Responsibility |
|---|---|---|
| Pironman 5 | Control plane | Dashboards, admin, orchestration, operator console |
| Pi NAS | Storage plane | Files, backups, logs, recordings, datasets |
| AI Cluster | Compute plane | Inference, indexing, backend services, experimentation |
| Dog Robotics Program | Edge robotics plane | Movement, sensors, interaction, embodiment |

### Expected interaction model
- The **Pironman 5** manages and monitors the rest of the lab.
- The **Pi NAS** stores files, logs, recordings, CAD assets, and project backups.
- The **AI Cluster** provides heavier services that are selectively turned on and for AI inference that should not run directly on the other devices.
- The **Dog** acts as the mobile edge device and communicates with the other systems when needed.

---

## 5. Recommended Near-Term Roadmap

### Step 1 - Stabilize Pironman 5
- finalize dashboard access
- verify fan control
- verify RGB control
- verify touchscreen behavior
- document remote access workflow

### Step 2 - Finalize Pi NAS Design
- choose final storage layout
- separate OS from bulk storage if practical
- validate thermals, networking, and drive strategy
- establish file shares and backup jobs

### Step 3 - Define The First AI Node
- decide whether the first version is a single stronger node or a small cluster
- define its first useful workloads
- connect it cleanly to the control and storage layers

### Step 4 - Start The Dog Program
- complete Phase 1 with the SunFounder Crab kit
- move into the Phase 2 microdog build
- iterate until the full dog platform is justified

---

## 6. Hardware Threads Already In Scope

### Pironman 5
- Pironman 5 / Pironman 5 Max
- SunFounder dashboard
- fan control
- RGB control
- touchscreen integration

### Pi NAS
- Quad SATA HAT
- 4 x SATA SSDs
- separate OS drive
- NVMe boot or cache path
- 2.5G Ethernet

### AI Cluster
- Raspberry Pi cluster options
- Radxa cluster options
- switch-based topology
- PoE possibilities
- possible x86 or mini-ITX compute node

### Dog Robotics Program
- SunFounder Crab kit
- microdog with 9G servos
- larger servo platform later
- battery-powered operation
- stable 5V regulation
- custom PCB later
- 3D printer purchase for later dog phases

---

## 7. Assumptions And Planning Notes

- The AI Cluster may begin as one stronger node before it becomes a true cluster.
- The Dog program is intentionally phased because the final design should be informed by earlier prototypes.
- Custom PCB design and 3D printing belong to later dog phases, not the first learning builds.
- The Dog should remain an edge device even when it gains assistant features. Heavy compute should stay offboard when practical.

---

## 8. Final Recommendation

If you want the cleanest long-term direction, keep the project order and responsibilities disciplined:

- **Pironman 5** first as the control and operator node
- **Pi NAS** second as the storage backbone
- **AI Cluster** third as the compute tier
- **Dog Robotics Program** last as the flagship multi-phase robotics effort

That structure reduces confusion, keeps each system focused, and gives the Dog project the support it will eventually need.

---

## 9. One-Line Summary

**Pironman 5 = control plane**  
**Pi NAS = storage backbone**  
**AI Cluster = compute tier**  
**Dog = multi-phase robotics flagship**
