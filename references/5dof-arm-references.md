# Larger 5-DOF robotic arm references

This page records substantial reference arms. Compact desktop, STEM, and hobby-servo arms are deliberately excluded from the main comparison.

Verification status means the data shown is confirmed against an official manufacturer page or manual, not merely against a reseller listing.

| Reference | Independently actuated axes | Verified payload/reach | Actuation and feedback | Controller or communications | Official source |
|---|---|---|---|---|---|
| Lynxmotion SES-P 550 | Not independently verified; advertised as a 5-DOF arm, but joint-table counts require manual verification | Not verified from an official source | Smart/RC servo-type SES modular joints are indicated by the SES system; exact joint servos, gearboxes and feedback revision are not verified | Not verified from an official source | [SES-P 550 wiki](https://wiki.lynxmotion.com/info/wiki/lynxmotion/view/ses-pro/ses-pro-arms/ses-pro-550-5-dof-arm/) |
| Lynxmotion SES-P 900 | Not independently verified; advertised as a 5-DOF arm, but joint-table counts require manual verification | Not verified from an official source | SES modular construction; exact actuator, gearbox and encoder data are not verified | Not verified from an official source | [SES-P 900 wiki](https://wiki.lynxmotion.com/info/wiki/lynxmotion/view/ses-pro/ses-pro-arms/ses-pro-900-5-dof-arm/) |
| HEBI R-Series 5-DOF | Five-axis kit documented as R-series arm kit A-2240-05 | Not verified from an official source for payload, reach and arm weight | HEBI R-series actuator modules; onboard position feedback is part of the HEBI actuator family | HEBI API and network control; exact kit interface should be taken from the manual | [A-2240-05 assembly manual](https://docs.hebi.us/resources/kits/assyInstructions/A-2240-05_Manual.pdf) |
| HEBI T-Series 5-DOF | Five-axis kit A-2580-05 | Not verified from an official source for payload, reach and arm weight | HEBI T-series actuator modules; exact module sequence and output feedback must come from the datasheet | HEBI APIs and networked actuator bus; exact kit power requirements require the datasheet | [A-2580-05 datasheet](https://docs.hebi.us/resources/kits/datasheets/t-series/A-2580-05_Datasheet.pdf), [HEBI hardware](https://docs.hebi.us/hardware.html) |
| igus ReBeL 5-DOF | 5-DOF model only; the igus ReBeL page lists 6 axes for the cobot variant and must not be substituted | Manufacturer-stated 664 mm maximum reach and 400 mm nominal reach; 2 kg payload; repeatability ±1 mm | Lubrication-free strain-wave gear and plastic gear construction; exact motor/encoder electronics require the 5-DOF manufacturer's documentation | Integrated base control, Ethernet, WLAN, Modbus TCP, CRI, ROS 1/2, Python and free control software | [igus ReBeL](https://igusrebel.com/) |
| UFACTORY xArm 5 | Five-axis arm in the xArm series | Manufacturer technical page confirms 700 mm series Cartesian range, 3 kg payload for xArm 5 and ±0.1 mm repeatability | xArm arm joints with integrated actuators and electronic feedback; detailed joint transmission is not claimed here | 24 V control, Ethernet/private TCP, RS-485, ROS/Python/C++; UFACTORY Studio | [xArm product series](https://www.ufactory.cc/products/ufactory-xarm-series), [technical specifications](https://docs.xarm.ufactory.cc/8.technical_specifications.html) |

## Lynxmotion SES-P 550

- Official reference: [SES-P 550 arm](https://wiki.lynxmotion.com/info/wiki/lynxmotion/view/ses-pro/ses-pro-arms/ses-pro-550-5-dof-arm/)
- Verification: the official page is retained as the primary source, but payload, reach, actuator SKU, feedback, communications and CAD availability could not be verified here. Those fields remain **Not verified from an official source**.
- DOF note: the page's title and advertised configuration identify a 5-DOF arm, but the manufacturer's joint table must be checked against actual independent joints. Do not silently count gripper travel or a fixed wrist link as an actuated axis.
- Lessons for this project: inspect the SES modular joint arrangement for shoulder/elbow separation, use the project-wide 300–400 mm planning reach only for rough comparison, and verify any servo stall-torque figure against continuous torque and thermal limits.

## Lynxmotion SES-P 900

- Official reference: [SES-P 900 arm](https://wiki.lynxmotion.com/info/wiki/lynxmotion/view/ses-pro/ses-pro-arms/ses-pro-900-5-dof-arm/)
- Verification: payload, reach, actuator SKU, gear ratio, feedback, communication, power and CAD availability are **Not verified from an official source**.
- DOF note: the arm page name is not sufficient proof of five independently actuated joints. Its joint table must be reconciled with the advertised 5-DOF description.
- Lessons for this project: keep joint-output angle measurement and transmission rigidity separate; the larger arm's scale should inform actuator sizing rather than its industrial payload being copied into a 250–500 g prototype.

## HEBI R-Series 5-DOF

- Official manual: [A-2240-05_Manual.pdf](https://docs.hebi.us/resources/kits/assyInstructions/A-2240-05_Manual.pdf)
- HEBI hardware index: [docs.hebi.us/hardware.html](https://docs.hebi.us/hardware.html)
- Verified scope: an HEBI assembly manual exists for kit A-2240-05 and is the authoritative document for its five-axis R-series configuration.
- Not verified: exact payload at maximum/half reach, reach, arm mass, final actuator module list, gravity compensation, CAD assets and full power requirements. Confirm these from the kit manual before using a number.
- Lessons for this project: study actuator-module placement at the joints, local feedback and networked command architecture. HEBI actuator modules and compensation mechanisms are much heavier and more expensive than a 3D-printed ESP32 prototype needs.

## HEBI T-Series 5-DOF

- Official datasheet: [A-2580-05 Datasheet](https://docs.hebi.us/resources/kits/datasheets/t-series/A-2580-05_Datasheet.pdf)
- HEBI hardware index: [docs.hebi.us/hardware.html](https://docs.hebi.us/hardware.html)
- Verified scope: kit A-2580-05 is the official T-series 5-DOF hardware datasheet target.
- Not verified: payload, reach, arm weight, exact actuator modules and sequence, joint limits, feedback resolution, gravity compensation, CAD and electrical limits. Use only the datasheet values for this exact kit.
- Lessons for this project: centralized networked actuators are conceptually useful, but the ESP32 should remain the project controller; each HEBI actuator does not imply an external CPU requirement.

## igus ReBeL 5-DOF

- Official reference: [igus ReBeL](https://igusrebel.com/)
- Manufacturer-confirmed data on the ReBeL page: 2 kg payload, 664 mm maximum reach, 400 mm nominal reach, ±1 mm repeat accuracy, 8 kg arm mass, integrated control and plastic strain-wave gear construction.
- Version caution: the live page describes a ReBeL cobot with 6 axes. Confirm the 5-DOF product configuration and exact component/gearbox data in a 5-DOF-specific official PDF or manual before mixing data.
- Lessons for this project: integrated cabling, a protected base controller and strain-wave gearing are relevant concepts. For a 250–500 g prototype, ±1 mm repeatability and 2 kg payload capacity are significantly beyond the assumed requirement.

## UFACTORY xArm 5

- Official product series: [UFACTORY xArm](https://www.ufactory.cc/products/ufactory-xarm-series)
- Technical specifications: [xArm technical specifications](https://docs.xarm.ufactory.cc/8.technical_specifications.html)
- Developer resources: [xArm documentation](https://docs.xarm.ufactory.cc/)
- Manufacturer-confirmed common series data: 700 mm Cartesian X/Y range is reported for the xArm series, 180 deg/s maximum joint speed, 1 m/s end-effector speed, ±0.1 mm repeatability, 24 V DC arm supply, Ethernet/private TCP and 500 W recommended power; the 3 kg payload is associated with xArm 5 on the series page.
- Joint limits and exact actuator/gearbox construction: verify against the xArm 5-specific hardware manual or technical datasheet before design use.
- Lessons for this project: use joint limits, repeatability testing and staged software safety as references. Do not import xArm's 3 kg payload or 700 mm reach directly into a 300–400 mm 3D-printed arm; lower-cost actuator sizing and test loading are more appropriate.

## Excluded compact arm note

DFRobot, Adeept, Hiwonder, Bench Robotics, generic Arduino/ESP32 hobby-servo builds and LeRobot SO-100/SO-101 are not primary comparison arms here. A model-specific smart servo may still be listed only as an actuator component.
