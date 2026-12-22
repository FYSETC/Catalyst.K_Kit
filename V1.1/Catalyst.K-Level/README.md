# Catalyst.K-Level

![](https://resource-wangsu.helplook.net/docker_production/r1hy6v/article/KFaP3NVk/6b2a89a85b5be.png)

# Introduction
Catalyst.K Leveling is a high-precision leveling control solution designed specifically for 3D printers. Integrating high-precision load cell technology and supporting the Klipper firmware ecosystem, the board achieves superior automatic leveling performance through real-time pressure monitoring, thereby enhancing the quality and stability of the first printed layer.

# Features 
- Main Controller: STM32F042F6P6 (High-performance ARM Cortex-M0 32-bit microcontroller)

- Weighing/Data Acquisition Chip: HX711 (24-bit high-precision A/D converter with built-in voltage regulator)

- Communication Interface: RS-232 standard serial communication

- System Compatibility: Full support for Klipper open-source firmware

- Applications: Automatic bed/nozzle leveling for 3D printers, pressure sensing
# Applications 
- High-Precision Sensing: Equipped with the dedicated HX711 ADC chip, ensuring highly accurate pressure sensing with minimal drift.

- Native Klipper Support: Seamlessly integrates with Klipper systems, utilizing high-speed RS-232 data transmission to meet the demands of high-precision leveling calculations.

- Compact Design: Features a space-efficient layout, making it easy to integrate into various printer configurations.

- Industrial-Grade Control: Powered by a stable STM32 core, ensuring rapid response for leveling operations.

# Firmware Configuration
Catalyst.K LevelingMCU uses the bootloader-free mode by default, and the configuration is as follows:
![](https://resource-wangsu.helplook.net/docker_production/r1hy6v/article/KFaP3NVk/6b2a89d6c72df.png)

![](https://resource-wangsu.helplook.net/docker_production/r1hy6v/article/KFaP3NVk/6b2a89e24993f.png)

## Firmware Upload
Use the following commands to compile and upload the firmware.
```
cd ~/klipper
make flash FLASH_DEVICE=0483:df11
```
!!! attention Important
During normal operation, PA0, PA1, PA5, and PA6 should all be at a low logic level; please do not set them to a high logic level.
!!!

# Calibration

1. Remove everything from the build plate.
2. Start the interactive calibration utility by runing the following command.
```
LOAD_CELL_CALIBRATE
```
The calibration process consists of three steps/commands:
- TARE - Establish zero force value and set reference_tare_counts
- CALIBRATE GRAMS="value" - Apply known force and calculate counts_per_gram
- ACCEPT - Save calibration results to configuration

3. Next run the TARE command to zero the load cell.
```
TARE
```
4. Apply a known weight. For a bed mounted load cell, place an object of known weight on the bed. Ideally use a large percentage of the load cell's rated capacity (e.g., 5 kg for a 5 kg load cell).
5. Run CALIBRATE GRAMS="value" for example
```
CALIBRATE GRAMS=5000
```
6. Now run ACCEPT.
```
ACCEPT
```
7. And finally run SAVE_CONFIG once complete and remove the weight from the build plate.
```
SAVE_CONFIG
``` 

# Where To Buy
www.fysetc.com

# Technical Support Channel
support@fysetc.com
https://discord.gg/jhggA25NW4
