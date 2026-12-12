# Hardware component references

Use the exact manufacturer datasheet and revision for every purchase candidate. The entries below distinguish official specifications from values that could not be verified here.

## Smart serial servos

| Component | Official source | Key verification points | Status |
|---|---|---|---|
| Feetech STS3215 | [Feetech RC](https://www.feetechrc.com/) | Exact voltage range, stall/continuous torque, speed, gear construction, 4096-class or other position resolution, TTL serial baud/protocol, feedback fields, connector and wiring | Product-specific details not fully verified from an official datasheet in this repository |

Search by exact model and revision, not only “STS3215”. Confirm whether the seller unit is genuine, the operating supply voltage, bus voltage level, peak current and continuous current. Smart-servo onboard feedback is useful for motor-side position/telemetry, but an external joint encoder is still required to detect backlash or deflection downstream of a gearbox.

## Conventional RC servos

| Component | Official source | Key points |
|---|---|---|
| TowerPro MG996R | [TowerPro MG996R](https://www.towerpro.com.tw/product/mg996r/) | Use the exact MG996R unit's official table for voltage, torque, speed and pulse range. Genuine and clone behavior varies. Stall torque is a limit near the stall condition, not continuous operating torque. |
| PCA9685 | [NXP PCA9685 datasheet](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf) | 16-channel I2C PWM controller. It generates PWM signals; it does not supply motor power and it provides no joint feedback. |

Never use the PCA9685's output supply or an ESP32 5 V rail as the servo power source. Servo supply and logic ground must be designed with simultaneous current, voltage drop and signal-level requirements in mind.

## Stepper motors and drivers

| Component | Official source | Notes |
|---|---|---|
| NEMA 17 motor family | [Pololu stepper motors](https://www.pololu.com/category/120/stepper-motors) | NEMA 17 is a mounting frame size. The datasheet must give holding torque, torque-speed curve, current, resistance, inductance, dimensions and thermal limits. |
| TMC2209 | [Analog Devices TMC2209](https://www.analog.com/en/products/TMC2209.html) | Quiet STEP/DIR/UART driver for suitable NEMA 17 currents; board-module cooling and continuous-current rating vary. |
| TMC5160 | [Analog Devices TMC5160](https://www.analog.com/en/products/TMC5160.html) | SPI/STEP/DIR-capable controller/driver IC for higher-current external MOSFET designs; validate the complete module's cooling and power stage. |
| Toshiba stepper/transistor products | [Toshiba semiconductors](https://toshiba.semicon-storage.com/) | Use exact Toshiba IC or motor-model documentation; a manufacturer's homepage is not a substitute for a datasheet. |
| Leadshine drives | [Leadshine](https://www.leadshine.com/) | External stepper drive family; match exact model, phase current, supply voltage, STEP/DIR electrical requirements and motor inductance. |

TMC2209 and TMC5160 are integrated controller/driver solutions with different integration and current-scaling roles. A board sold as TMC2209 or TMC5160 must be checked as a complete module: maximum phase current, sense resistor, cooling, supply voltage and logic-voltage tolerance are module-specific.

TB6600-style modules and DM542-class drives are external STEP/DIR drivers. TB6600 labels cover many clones and board revisions; DM542 is a drive class rather than one universal datasheet. Verify DIP settings, phase-current capability, input pulse levels, alarm behavior and supply range for the exact hardware.

## Magnetic encoders

| Encoder | Official source | Resolution/interface | Application limits |
|---|---|---|---|
| AS5600 | [ams OSRAM AS5600](https://ams-osram.com/products/sensor-solutions/position-sensors/ams-as5600) | 12-bit magnetic angle output; I2C/analog/PWM options depend on configuration | Suitable for motor or joint feedback only with correct magnet and mechanical runout; no gearbox or joint downstream accuracy is gained unless mounted at the joint output |
| AS5048A | [ams OSRAM AS5048A](https://ams-osram.com/products/sensor-solutions/position-sensors/ams-as5048a) | 14-bit angle output; SPI/PWM and ABI options depending on device configuration | Higher resolution does not remove magnet eccentricity or mounting stiffness errors; suitable only with a mechanically qualified magnet mount |
| AS5047P | [ams OSRAM AS5047P](https://ams-osram.com/products/sensor-solutions/position-sensors/ams-as5047p) | High-resolution magnetic sensor; SPI and incremental/ABI/PWM options depend on exact configuration | Verify exact package, magnet, interface and output mode; motor-side and joint-output limitations are still mechanical |

Resolution is not total accuracy. Use a diametrically magnetized magnet centered on the rotation axis, keep it within the manufacturer's air-gap and alignment limits, and rigidly mount the PCB. At the motor shaft, the sensor sees motor/gearbox input motion. At the actual joint output, it can observe backlash and deflection but not eliminate them.

## Controller

| Component | Official source | Project role |
|---|---|---|
| ESP32 | [ESP-IDF ESP32 documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/) | Preferred main controller for motion commands, sensor/encoder interfaces, telemetry and Wi-Fi. No separate external CPU is assumed. |

Keep ESP32 GPIO and 5 V-tolerant interfaces separated. Confirm the exact ESP32 module's ADC, I/O voltage, current, flash and peripheral constraints. Do not introduce an external computer as a required control dependency.
