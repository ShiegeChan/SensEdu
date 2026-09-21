<p align="center">
  <img src="https://ik.imagekit.io/vladysor/SensEdu/SensEdu.png?updatedAt=1737991670936">
</p>

<p align="center"><b>Ultrasonic Development Shield for Arduino GIGA R1</b><br>
Designed for education - easy entry into ultrasonic sensing and research</p>

<p align="center">
  <a href="https://github.com/ShiegeChan/SensEdu/releases/" target="_blank">
    <img src="https://img.shields.io/github/v/release/ShiegeChan/Edusense?include_prereleases" alt="latest release" />
  </a>
  <a href="https://github.com/ShiegeChan/SensEdu/commits/main" target="_blank">
    <img src="https://img.shields.io/github/last-commit/ShiegeChan/Edusense" alt="latest commit" />
  </a>
</p>

<b>
<p align="center">
	<a href="https://github.com/ShiegeChan/SensEdu/releases" target="_blank">Download</a> ·
	<a href="https://sensedu-shield.com/getting-started/" target="_blank">Getting Started</a> ·
	<a href="https://sensedu-shield.com/projects/" target="_blank">Example Projects</a> ·
	<a href="https://sensedu-shield.com" target="_blank">Documentation</a> ·
	<a href="https://sensedu-shield.com/contributing/" target="_blank">Contribution</a>
</p>
</b>

## Features

* **Custom Shield Design** for <a href="https://docs.arduino.cc/hardware/giga-r1-wifi/?queryID=undefined" target="_blank">Arduino GIGA R1 WiFi</a> and mechanically compatible boards (e.g., <a href="https://www.infineon.com/evaluation-board/KIT-A2G-TC375-ARD-SB" target="_blank">AURIX™ TC375 Shieldbuddy</a>). It extends the board with sensors:
  * **4x Infineon MEMS microphones**: capable of operating in ultrasonic range at approx. 20-80 kHz (<a href="https://www.infineon.com/assets/row/public/documents/24/49/infineon-im73a135-datasheet-en.pdf" target="_blank">datasheet</a>).
  * **2x Ultrasonic Transducers**: transmit ultrasonic waves with a center frequency of ~33kHz (<a href="https://www.farnell.com/datasheets/4413630.pdf?_gl=1*1fltz5c*_gcl_au*MTQwMTY3ODgxOC4xNzI2NDc2MDYw" target="_blank">datasheet</a>).
  * **4x Instrumentation Amplifiers**: dual-channel parts providing 8x channels total, four wired to the on-board MEMS microphones and four routed to external pin headers for connecting additional sensors such as surface EMG electrodes (<a href="https://www.analog.com/media/en/technical-documentation/data-sheets/ad8426.pdf" target= "_blank">datasheet</a>).
  * **1x Infineon Barometric Air Pressure Sensor**: provides pressure and temperature measurements; ideal for indoor and outdoor navigation, weather stations, drones, and more (<a href="https://www.infineon.com/assets/row/public/documents/24/49/infineon-dps368-datasheet-en.pdf" target="_blank">datasheet</a>).
  * **1x Sensirion Humidity & Temperature Sensor**: provides relative humidity and temperature readings for environmental compensation and weather monitoring (<a href="https://sensirion.com/media/documents/33FD6951/67EB9032/HT_DS_Datasheet_SHT4x_5.pdf" target="_blank">datasheet</a>).
* **Low-Level SensEdu Library** for Arduino GIGA R1 that serves as a basic abstraction layer for the STM32H747 peripherals and provides default configurations for all sensors. It is implemented at the register level based on <a href="https://www.st.com/resource/en/reference_manual/rm0399-stm32h745755-and-stm32h747757-advanced-armbased-32bit-mcus-stmicroelectronics.pdf" target="_blank">STM32H747 Reference Manual</a> and <a href="https://developer.arm.com/documentation/ddi0403/latest/" target="_blank"> Armv7-M Architecture Reference Manual</a>, ensuring simplicity and expandability. Extensive examples are included to demonstrate library's functionality.
* **Example projects** show how to use SensEdu to achieve your learning goals. See the full implementation for pulsed time-of-flight distance measurements, FMCW ranging, FSK-modulated communication, a weather station, and other projects.
* **MATLAB and Python scripts** enable visualization and post-processing of recorded data transferred via USB or Wi-Fi.


## Preview

<p align="center" style="margin:0">
  <img src="https://ik.imagekit.io/vladysor/SensEdu/UltraSoundDistanceMeasurements.png?updatedAt=1737991669929" width="49%">
  <img src="https://ik.imagekit.io/vladysor/SensEdu/xcorr.png?updatedAt=1737991668627" width="49%">
  <img src="https://ik.imagekit.io/vladysor/SensEdu/WiFi_comms.png?updatedAt=1737991665342" width="49%">
  <img src="https://ik.imagekit.io/vladysor/SensEdu/ChirpSignalGen.png?updatedAt=1741772505954" width="49%">
  <img src="https://ik.imagekit.io/vladysor/SensEdu/FMCW.png?updatedAt=1741703584379">
</p>


## Installation

1. Open the <a href="https://www.arduino.cc/en/software" target="_blank">Arduino IDE</a> and install the **Arduino Mbed OS Giga Boards** package via the Boards Manager.
2. Install the **SensEdu** library via the Library Manager.
3. To run the example projects, download the <a href="https://github.com/ShiegeChan/SensEdu/releases" target="_blank">latest release</a> and extract the **projects** folder anywhere on your system.

> A more complete walkthrough is available in the <a href="https://sensedu-shield.com/getting-started/" target="_blank">Getting Started</a> guide on the documentation website.


## Starting a Project

To get started, you can explore the hardware interface by following the examples provided in the SensEdu library (`Arduino\libraries\SensEdu\examples\`). A detailed description of all functions can be found in the <a href="https://sensedu-shield.com/library/" target="_blank">Documentation</a> under the "SensEdu Library" section.

In the `projects/` directory, you will find several complete projects designed for this board, including:
* **Ultrasonic Pulse-Echo Ranging**
* **Ultrasonic 3D Tracking**
* **Ultrasonic Chirp Generation**
* **Ultrasonic FMCW Ranging**
* **Ultrasonic FSK Communication Link**
* **Audio Recorder**
* **EMG BioInputs** - *coming soon*
* **Weather Station**

Detailed overview for each project is available in the "Projects" section of the <a href="https://sensedu-shield.com/projects/" target="_blank">Documentation</a>.


## Support

If you would like to contribute, please open a pull request!
Suggest improvements or check out already opened <a href="https://github.com/ShiegeChan/SensEdu/issues" target="_blank">issues</a> to help fix bugs or add new features.

## Acknowledgments

SensEdu was made possible thanks to these tools and libraries:

* [Arduino], [Arduino IDE 2.x] and the [Arduino Mbed OS Giga Core]
* [STM32H747 Documentation] and [STM32CubeMX]
* [Arm CMSIS-DSP]
* [XENSIV™ Digital Pressure Sensor Arduino Library] and [Sensirion SHT4x Arduino Library]
* [KiCad]
* [MATLAB] and [Python]
* [Manim Community]
* [Jekyll] and [Just the Docs] template


## License

* [**GPL-3.0 license**](https://github.com/ShiegeChan/SensEdu/blob/main/LICENSE)

### Third-party components

The SensEdu library bundles a subset of [Arm CMSIS-DSP] (floating-point FIR filtering) in `libraries/SensEdu/src/cmsis/`, so that filtering examples build without an extra dependency. Those files are Copyright (c) 2010-2021 Arm Limited and licensed under the [Apache License 2.0](libraries/SensEdu/src/cmsis/LICENSE.txt), which is compatible with GPL-3.0. Attribution and the list of modifications are in [NOTICE.txt](libraries/SensEdu/src/cmsis/NOTICE.txt).


[Arduino IDE 2.x]: https://github.com/arduino/arduino-ide
[Arduino]: https://www.arduino.cc/
[Arduino Mbed OS Giga Core]: https://github.com/arduino/ArduinoCore-mbed
[Arm CMSIS-DSP]: https://github.com/ARM-software/CMSIS-DSP
[XENSIV™ Digital Pressure Sensor Arduino Library]: https://github.com/Infineon/arduino-xensiv-dps3xx
[Sensirion SHT4x Arduino Library]: https://github.com/Sensirion/arduino-i2c-sht4x
[STM32H747 Documentation]: https://www.st.com/en/microcontrollers-microprocessors/stm32h747-757/documentation.html
[STM32CubeMX]: https://www.st.com/en/development-tools/stm32cubemx.html
[MATLAB]: https://www.mathworks.com/products/matlab.html
[Python]: https://www.python.org/
[Manim Community]: https://docs.manim.community/en/stable/index.html
[Jekyll]: https://jekyllrb.com/
[Just the Docs]: https://just-the-docs.com/
[KiCad]: https://www.kicad.org/