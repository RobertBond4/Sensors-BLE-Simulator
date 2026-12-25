# Sensors BLE Simulator - V1.0.1

Windows Bluetooth Low Energy (BLE) sensor simulator for the Sensors Android application (BTLESensors).

Developed independently in the UK, the simulator allows users to test all four supported sensor types without purchasing or building physical sensor hardware.

## Downloads

[Download the latest Windows BLE Simulator](https://github.com/RobertBond4/Sensors-BLE-Simulator/releases/latest)

[Previous releases and PDF User Guide](https://github.com/RobertBond4/Sensors-BLE-Simulator/releases)

The Windows application is self-contained and does not require a separate .NET installation.

## What's New in V1.0.1

- Bluetooth device identity displayed within the Windows simulator.
- Easier identification of the Windows computer in the Android Bluetooth device list.
- Full simulation of all four supported sensor types retained.

## Android Application

The BTLESensors Android application has successfully completed Google Play closed testing and has been granted production access.

Public release is pending.

[BTLESensors on Google Play](https://play.google.com/store/apps/details?id=uk.co.robert.btlesensors)

The Android application also includes a built-in emulator mode, allowing users to explore all four sensor types without physical sensors, Bluetooth hardware or the Windows simulator.

The Windows simulator provides an additional means of testing live Bluetooth communication.

## Supported Sensors

- CaliPile infrared temperature
- SHT3x temperature and relative humidity
- MLX90640 32 x 24 thermal imaging
- Honeywell ABP2 pressure and temperature
- Adjustable battery voltage for all four sensor types

## Screenshots

The following screenshots demonstrate live Bluetooth communication between the Windows simulator and the Sensors Android application.

### MLX90640 - Thermal Imaging

Adjustable background temperature, hot spot temperature and random thermal noise.

| Windows BLE Simulator | Sensors Android App |
| :---: | :---: |
| <img src="screenshots/IRGrid.png" width="550"> | <img src="screenshots/IRGrid%20Android.jpg" width="230"> |

### CaliPile - Infrared Temperature

Independent adjustment of ambient and object temperatures with live graphical monitoring.

| Windows BLE Simulator | Sensors Android App |
| :---: | :---: |
| <img src="screenshots/IRTemperature.png" width="550"> | <img src="screenshots/ITTemp%20Adroid.jpg" width="230"> |

### SHT3x - Temperature and Humidity

Adjustable temperature and relative humidity, including simulated battery voltage monitoring.

| Windows BLE Simulator | Sensors Android App |
| :---: | :---: |
| <img src="screenshots/TempHumidity.png" width="550"> | <img src="screenshots/TempHimidity%20Android.jpg" width="230"> |

### Honeywell ABP2 - Pressure and Temperature

Adjustable pressure, sensor rating and temperature, with pressure displayed in bar or PSI.

| Windows BLE Simulator | Sensors Android App |
| :---: | :---: |
| <img src="screenshots/Pressure.png" width="550"> | <img src="screenshots/Pressure%20Android.jpg" width="230"> |

## Android Application Features

- Live thermal imaging with multiple colour palettes
- Thermal image smoothing
- Minimum and maximum temperature tracking
- Date and time overlays
- Thermal MP4 video recording with optional sound
- Live temperature, humidity and pressure charts
- PDF chart and CSV data exports
- PNG thermal image exports
- Multiple language support
- Bluetooth LE device filtering
- Portrait and landscape operation on phones and tablets
- Built-in emulator for all four sensor types
- Emulator recordings and exported files clearly identified as simulated data

## System Requirements

- Windows 11 or compatible Windows 10, 64-bit
- Bluetooth LE adapter supporting peripheral mode
- Android phone or tablet running Android 8.0 or later
- BTLESensors Android application

No physical sensor hardware is required.

## Getting Started

1. Download and extract the Windows simulator ZIP file.
2. Enable Bluetooth on both devices.
3. Open the BTLESensors Android application.
4. Run SensorSimulator.exe on the Windows computer.
5. Note the Bluetooth device identity displayed in the Windows simulator.
6. Locate and select the corresponding Windows Bluetooth device in the Android application.
7. Select the required sensor type and start sampling.
8. Adjust the simulator sliders to generate live sensor readings.

The Android application settings allow scanning for all Bluetooth LE devices. There is no requirement to rename your Windows computer.

If the Windows simulator is not detected, ensure that the Android application is running before starting the Windows simulator.

Please refer to the PDF User Guide for further instructions.

## Feedback and Support

Bug reports, suggestions and feedback are welcome.

[GitHub Issues](https://github.com/RobertBond4/Sensors-BLE-Simulator/issues)

## Copyright

Copyright (C) 2026 Robert Bond. All rights reserved.

The Windows simulator is provided free of charge for testing and evaluation. Source code is not included.
