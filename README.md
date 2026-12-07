# Custom 6-DOF Harmonic-Drive PCB Assembly Arm

A complete design and software package for a 6-DOF desktop arm that places SMD and through-hole parts on custom PCBs: UR3e-standard kinematics in CNC 6061-T6 links on hollow-shaft harmonic modules, a 1 kHz EtherCAT control stack with OpenPnP and ROS 2, fiducial vision with kinematic calibration, and the operator tooling that runs it.

> Three parts of this come from other people. The kinematic model follows the **Universal Robots UR3e**, which Universal Robots publishes under BSD-3-Clause; the joints are commercial **ZeroErr eRob** harmonic modules; and the machine targets **OpenPnP 2.x** as its host software. The mechanical design, actuator sizing, CAD and DXF, URDF, control stack, vision pipelines, calibration, HMI, job optimiser and documentation in this repo are mine. The repeatability, stiffness and actuator margins quoted below are computed from the design model by the verification script in the repo, not measured on a built machine. The source code is private; I'm happy to walk through it or give access on request.

## What it covers

| Layer | What was built |
| --- | --- |
| **Mechanical design** | UR3e-standard geometry in pocketed 6061-T6 box beams with H7 pilot bores: STEP solids, DXF shop drawings, a parametric OpenSCAD generator, and CNC RFQ sheets with per-part tolerances |
| **Actuator sizing** | Joint-by-joint harmonic module selection with gravity, S-curve acceleration and 25 N through-hole insertion loads, verified by script with continuous and peak safety factors, plus workspace and payload curves |
| **Simulation** | Simulation-ready 6-DOF URDF for RViz 2, MoveIt 2, MuJoCo and PyBullet, and a browser-based inverse kinematics and workspace explorer |
| **Control stack** | 1 kHz CiA-402 EtherCAT master with anti-jump encoder sync, brake control and a Jacobian tip-force estimate, driving a 1 kHz minimum-jerk S-curve motion server with a through-hole wiggle-insertion routine, OpenPnP 2.x machine configuration, and ROS 2 bring-up with controller configuration |
| **Vision and calibration** | Sub-pixel circular fiducial detection, three-point affine PCB warping, SMD pad and theta alignment, bent-pin inspection, a 1:1 25-fiducial calibration target, and a 25-pose least-squares kinematic and encoder-offset calibration |
| **Operator tooling** | A browser jog pendant with live joint torque gauges and auto-changer control, a KiCad and Altium `.pos` job optimiser with feeder assignment and 2-Opt path planning, and a Windows desktop studio app that starts the whole stack |
| **Build pack** | Assembly guide with bolt torque schedule and a 10-point commissioning checklist, electrical and pneumatic schematic, and the calibration reference PCB fabrication package |

## Architecture

```mermaid
flowchart LR
    CAD[CAD: STEP, DXF, OpenSCAD] --> URDF[6-DOF URDF]
    URDF --> SIM[RViz 2 / MoveIt 2 / MuJoCo / PyBullet]
    POS[KiCad or Altium .pos job] --> OPT[Job optimiser]
    OPT --> SRV[1 kHz motion server :8899]
    HMI[Browser HMI pendant :8080] --> SRV
    OPN[OpenPnP 2.x] --> SRV
    SRV --> EC[1 kHz CiA-402 EtherCAT master]
    EC --> JNT[Harmonic joint modules J1-J6]
    CAM[Fiducial camera] --> VIS[Vision and calibration]
    VIS --> SRV
```

Everything that moves the arm goes through the motion server, which is the only path to the EtherCAT master: the job optimiser, the pendant and OpenPnP all hand it commands, and the vision pipeline corrects the offsets it applies.

## The machine

| Parameter | Value |
| --- | --- |
| Axes | 6 DOF, UR3e-standard geometry, 500 mm reach |
| Links | CNC 6061-T6 pocketed box beams, 6 mm walls, H7 pilot bores |
| Joints | ZeroErr eRob hollow-shaft harmonic modules, 48 V EtherCAT, 18 mm bore, dual 19-bit absolute encoders |
| Modelled repeatability | ±0.030 mm with standard modules, ±0.016 mm with high-accuracy modules on J1-J3, at R = 340 mm |
| PCB work zone | 380 x 280 mm precision zone on a 650 x 500 mm cast tooling plate |
| Control | 1 kHz CiA-402 EtherCAT master, 1 kHz S-curve motion server, OpenPnP 2.x, ROS 2 bring-up |
| Vision | Sub-pixel fiducial detection, affine PCB warp, bent-pin inspection, 25-pose calibration |

## Contact

Karim Abdelnasser — [github.com/karimabdelnasser39](https://github.com/karimabdelnasser39)
