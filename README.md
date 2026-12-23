# 5-DOF Robotic Arm - Hardware Research

Hardware research repository for a 5-degree-of-freedom robotic arm. This project is an engineering baseline: it is not a released design and it does not claim final payload, torque or motor specifications.

The repository compares actuator architectures, encoders, drivers, power distribution and ROS integration for an India-sourced prototype. CAD values and loaded bench measurements remain the basis for final actuator selection.

## Project objectives

- Establish J1-base, J2-shoulder, J3-elbow, J4-wrist-pitch and J5-wrist-roll joint conventions.
- Compare NEMA 17 stepper systems, Feetech smart serial servos and conventional hobby servos.
- Define motor-side versus joint-output feedback and closed-loop control strategies.
- Produce CAD-driven torque, speed, current and power-sizing templates.
- Separate low-level motion control from ROS 2 simulation and higher-level control.
- Document safety, procurement and validation requirements.

## Joint configuration

| Joint | Motion | Actuation consideration | Status |
|---|---|---|---|
| J1 | Base yaw | Horizontal-axis output, structure and bearing loads | TBD |
| J2 | Shoulder pitch | Highest gravity moment in most poses | TBD |
| J3 | Elbow pitch | Gravity and payload moment | TBD |
| J4 | Wrist pitch | Compact output torque and deflection | TBD |
| J5 | Wrist roll | Axial output torque and cable routing | TBD |
| Gripper | Open/close | Additional actuator; not counted as a primary arm joint | TBD |

Planning reach of 300-400 mm and payload of 250-500 g are provisional assumptions, not validated requirements. The gripper is documented separately unless the final requirement explicitly counts it as a sixth degree of freedom.

## Hardware research status

| Topic | Current status |
|---|---|
| Actuator architecture | Provisional comparison complete; no architecture selected |
| Torque and sizing | Method established; CAD inputs and payload remain TBD |
| Encoders | AS5600, AS5048A and AS5047P identified; mounting and accuracy remain TBD |
| Drivers | TMC2209 and TMC5160 are candidates for NEMA 17 systems |
| Smart servos | Feetech SC15/STS3215-class architecture identified; exact model and datasheet remain TBD |
| ROS | ROS 2 target proposed; reference projects collected |
| India BOM | Categories and verification template present; live prices TBD |
| Safety | Design and bench-test requirements defined; final hardware interlocks TBD |

No actuator should be purchased from stall torque or a seller's headline torque figure alone. Use the exact datasheet, torque-speed curve, continuous and peak current, thermal rating and CAD load model.

## Actuator options

1. **NEMA 17 stepper with encoder and gearing:** flexible and available in India, but requires careful current, thermal, backlash and control-loop engineering.
2. **Feetech smart serial servo:** compact bus wiring and integrated feedback; exact torque, voltage and protocol must be verified for the selected revision.
3. **MG996R hobby servo:** low-cost benchmark only. Stall torque is not continuous operating torque and does not establish suitability for a main joint.
4. **LeRobot SO-100/SO-101:** useful smart-servo and calibration reference. It is a compact open-architecture build, not a specification for this arm.

## Main references

- [Five-DOF Arm ZUP Description](https://github.com/odobot/fivedofarmzup_description): ROS 2 Humble, URDF/Xacro and RViz reference.
- [Robot Arm Control in ROS](https://github.com/mo7ammed-saleh/Robot_Arm_Control_in_ROS): legacy ROS 1 Melodic, Gazebo and MoveIt reference.
- [LeRobot SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100): compact smart-servo architecture reference.
- IEEE paper document `11722461`: title and findings remain unverified; see [sources](references/sources.md).

## Documentation

| Document | Purpose |
|---|---|
| [Hardware dashboard](robotic-arm-dashboard.html) | Local visual overview of the research and decisions |
| [Architecture comparison](docs/architecture-comparison.md) | Actuator architecture, trade-offs and provisional direction |
| [Actuators and encoders](docs/actuators-and-encoders.md) | Stepper, smart servo, hobby servo and encoder research |
| [Drivers and electronics](docs/drivers-and-electronics.md) | ESP32, drivers, feedback and power electronics |
| [Torque and power sizing](docs/torque-and-power-sizing.md) | Joint sizing equations and required CAD inputs |
| [Wiring and system architecture](docs/wiring-and-system-architecture.md) | Low-level and ROS 2 control architecture |
| [India BOM](docs/india-bom.md) | Procurement categories and TBD pricing |
| [Validation and safety](docs/validation-and-safety.md) | Bench tests and safety checklist |
| [5-DOF arm references](references/5dof-arm-references.md) | Larger arm and compact-arm boundaries |
| [Hardware references](references/hardware-references.md) | Component datasheets and verification notes |
| [Sources](references/sources.md) | Organized source register |

## Pending engineering decisions

- Freeze CAD link lengths, masses and centres of gravity.
- Define payload, reach, joint travel, speed and duty cycle.
- Select a five-joint architecture; do not assume each joint needs the same actuator.
- Decide motor-side or joint-output encoder placement.
- Verify actuator torque at output speed, gearbox efficiency and backlash.
- Select motor supply voltage and protected power distribution.
- Select ROS 2 transport and the ESP32 firmware interface.
- Obtain live Indian prices and exact seller provenance.

## Safety

Never power servos or steppers from an ESP32 board's USB or 5 V pin. Use separate protected actuator and logic supplies, a common ground where required, branch protection, cable strain relief and an accessible physical emergency stop. A software stop is not a substitute for mechanical and electrical isolation.
