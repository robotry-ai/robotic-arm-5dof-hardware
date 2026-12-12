# Sources and datasheets

Use manufacturer documentation as the primary authority. Seller listings are useful for availability and price, not for resolving conflicting technical specifications.

Detailed organization:
- [Large 5-DOF arm references](5dof-arm-references.md)
- [Hardware component references](hardware-references.md)

## Robotic-arm manufacturers

### Lynxmotion / RobotShop SES-P
- [SES-P 550 arm page](https://wiki.lynxmotion.com/info/wiki/lynxmotion/view/ses-pro/ses-pro-arms/ses-pro-550-5-dof-arm/)
- [SES-P 900 arm page](https://wiki.lynxmotion.com/info/wiki/lynxmotion/view/ses-pro/ses-pro-arms/ses-pro-900-5-dof-arm/)

### HEBI Robotics
- [A-2240-05 R-Series assembly manual](https://docs.hebi.us/resources/kits/assyInstructions/A-2240-05_Manual.pdf)
- [A-2580-05 T-Series datasheet](https://docs.hebi.us/resources/kits/datasheets/t-series/A-2580-05_Datasheet.pdf)
- [HEBI hardware documentation](https://docs.hebi.us/hardware.html)

### igus
- [ReBeL official page](https://igusrebel.com/)

### UFACTORY
- [xArm series product page](https://www.ufactory.cc/products/ufactory-xarm-series)
- [xArm technical specifications](https://docs.xarm.ufactory.cc/8.technical_specifications.html)
- [xArm developer documentation](https://docs.xarm.ufactory.cc/)

## Actuator and electronics manufacturers

### Smart serial servos
- [Feetech official](https://www.feetechrc.com/)

### RC servos and PWM
- [TowerPro MG996R](https://www.towerpro.com.tw/product/mg996r/)
- [NXP PCA9685 datasheet](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf)

### Stepper motors and drivers
- [Pololu NEMA 17 motors](https://www.pololu.com/category/120/stepper-motors)
- [Analog Devices TMC2209](https://www.analog.com/en/products/TMC2209.html)
- [Analog Devices TMC5160](https://www.analog.com/en/products/TMC5160.html)
- [Toshiba semiconductors](https://toshiba.semicon-storage.com/)
- [Leadshine](https://www.leadshine.com/)

### Magnetic encoders
- [ams OSRAM AS5600](https://ams-osram.com/products/sensor-solutions/position-sensors/ams-as5600)
- [ams OSRAM AS5048A](https://ams-osram.com/products/sensor-solutions/position-sensors/ams-as5048a)
- [ams OSRAM AS5047P](https://ams-osram.com/products/sensor-solutions/position-sensors/ams-as5047p)

### Controller
- [ESP-IDF ESP32 documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/)

## Manufacturer documentation starting points
- Analog Devices / Trinamic TMC2209: https://www.analog.com/en/products/tmc2209.html
- ams OSRAM AS5600 product documentation: https://ams-osram.com/products/sensor-solutions/position-sensors/ams-as5600
- Infineon / ams OSRAM magnetic position sensor documentation: https://www.infineon.com/
- TowerPro MG996R product documentation: https://www.towerpro.com.tw/
- Waveshare SC15 product page: https://www.waveshare.com/sc15-servo.htm
- Waveshare SC15 wiki: https://www.waveshare.com/wiki/SC15_Servo

## Research record required for every purchase candidate
- Exact manufacturer and full part number.
- Datasheet URL and revision/date.
- Supply voltage, continuous/peak current and thermal limits.
- Torque-speed curve, not only stall torque.
- Dimensions, mounting, mass and connector pinout.
- India seller URL, price, shipping and date checked.
- Clear note if the item is a clone/compatible product rather than genuine.

## Caveats
- NEMA 17 is a frame size, not a motor model or torque rating.
- MG996R listings may refer to clones with different performance.
- Smart-servo specifications are model/revision-specific; verify bus voltage, protocol, travel and current.
- Sensor resolution is not system accuracy. Magnet alignment, eccentricity, mounting stiffness, calibration and backlash all matter.

Prefer linking to official datasheets. Only commit datasheet copies if redistribution is permitted.
