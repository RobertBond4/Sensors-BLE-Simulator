
# Sensors BLE Simulator – V1.0.0

Windows Bluetooth Low Energy (BLE) sensor simulator for the Sensors Android application.

Developed independently in the UK, the simulator allows users to test all four supported sensor types without purchasing or building physical sensor hardware.

## Downloads

[Download the Windows BLE Simulator and PDF User Guide](https://github.com/RobertBond4/Sensors-BLE-Simulator/releases)

The Windows application is self-contained and does not require a separate .NET installation.

## Android Application – Closed Testing

The Sensors Android application is currently available through Google Play closed testing.

1. [Join the Sensors App Testers Google Group](https://groups.google.com/g/sensors-app-testers)
2. [Become an Android tester](https://play.google.com/apps/testing/uk.co.robert.btlesensors)
3. [Install the Sensors Android application](https://play.google.com/store/apps/details?id=uk.co.robert.btlesensors)

Please remain enrolled for at least 14 consecutive days, use the application regularly and provide feedback where possible.

## Supported Sensors

- CaliPile infrared temperature
- SHT3x temperature and relative humidity
- MLX90640 32 × 24 thermal imaging
- Honeywell ABP2 pressure and temperature
- Adjustable battery voltage for all four sensor types

## Screenshots

The following screenshots demonstrate live Bluetooth communication between the Windows simulator and the Sensors Android application.

### MLX90640 – Thermal Imaging

Adjustable background temperature, hot spot temperature and random thermal noise.

| Windows BLE Simulator | Sensors Android App |
| :---: | :---: |
| <img src="screenshots/IRGrid.png" width="550"> | <img src="screenshots/IRGrid%20Android.jpg" width="230"> |

### CaliPile – Infrared Temperature

Independent adjustment of ambient and object temperatures with live graphical monitoring.

| Windows BLE Simulator | Sensors Android App |
| :---: | :---: |
| <img src="screenshots/IRTemperature.png" width="550"> | <img src="screenshots/ITTemp%20Adroid.jpg" width="230"> |

### SHT3x – Temperature and Humidity

Adjustable temperature and relative humidity, including simulated battery voltage monitoring.

| Windows BLE Simulator | Sensors Android App |
| :---: | :---: |
| <img src="screenshots/TempHumidity.png" width="550"> | <img src="screenshots/TempHimidity%20Android.jpg" width="230"> |

### Honeywell ABP2 – Pressure and Temperature

Adjustable pressure, sensor rating and temperature, with pressure displayed in bar or PSI.

| Windows BLE Simulator | Sensors Android App |
| :---: | :---: |
| <img src="screenshots/Pressure.png" width="550"> | <img src="screenshots/Pressure%20Android.jpg" width="230"> |

## Android Application Features

- Live thermal imaging with multiple colour palettes
- Thermal image smoothing
- Minimum and maximum temperature tracking
- Date and time overlays
- Thermal video recording with optional sound
- Live temperature, humidity and pressure charts
- PDF and CSV data exports
- PNG thermal image exports
- Multiple language support
- Bluetooth LE device filtering

## System Requirements

- Windows 11 or compatible Windows 10, 64-bit
- Bluetooth LE adapter supporting peripheral mode
- Android phone or tablet running Android 8.0 or later
- Sensors Android application

No physical sensor hardware is required.

## Getting Started

1. Download and extract the Windows simulator ZIP file.
2. Run SensorSimulator.exe.
3. Enable Bluetooth on both devices.
4. Open the Sensors Android application.
5. Select the Windows Bluetooth device.
6. Select the required sensor type and start sampling.
7. Adjust the simulator sliders to generate live sensor readings.

The Android application settings allow scanning for all Bluetooth LE devices. There is no requirement to rename your Windows computer.

Please refer to the PDF User Guide for detailed instructions.

## Feedback and Support

Bug reports, suggestions and testing feedback are welcome.

- [GitHub Issues](https://github.com/RobertBond4/Sensors-BLE-Simulator/issues)
- [Sensors App Testers Google Group](https://groups.google.com/g/sensors-app-testers)

## Copyright

Copyright © 2026 Robert Bond. All rights reserved.

The Windows simulator is provided free of charge for testing and evaluation. Source code is not included.
