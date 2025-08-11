# Onboard IoT-Hat for Raspberry Pi Zero

![](images/2021-02-28-11-14-23.png)
![](https://img.shields.io/twitter/follow/onboardofficial?style=social)

## Overview
A custom IoT HAT for the Raspberry Pi Zero, designed for gardening applications. It allows you to monitor environmental conditions like soil moisture, temperature, and humidity, and can be expanded with displays and other sensors.

## Features
*   **Analog Sensing:** Onboard MCP3004 ADC to read up to 4 analog sensors.
*   **Soil Moisture Sensor:** Includes a sample Python script for reading a capacitive soil moisture sensor.
*   **Temperature Sensing:** NTC thermistor circuit for measuring temperature.
*   **Display Connectors:** Headers for both Nokia 5110 (SPI) and OLED (I2C) displays.
*   **LED Array:** Connector for an LED array for visual feedback.
*   **User Interface:** Two tactile switches (SW1, SW2) and a buzzer (BZ1).
*   **I2C and SPI Breakouts:** Standard I2C and SPI pins available for further expansion.

## Hardware
The board is designed as a HAT (Hardware Attached on Top) for the Raspberry Pi Zero.

### PCB Layout
![](images/2021-02-28-11-37-45.png)
![](images/2021-02-28-11-38-07.png)

### Components
- **ADC:** MCP3004
- **Thermsitor:** NTC [NCP18XH103F03RB](https://akizukidenshi.com/catalog/g/gP-05252/)
- **Zener Diode:** [3.0V](https://akizukidenshi.com/catalog/g/gI-07490/)
- **Resistors:** 10k, 1k, 200, 100, 1.5k
- **Switches:** 2x Tactile Switch (B3F-1000)
- **Buzzer:** 1x
- **Optional Displays:** [NOKIA5110 LCD](https://www.aliexpress.com/item/32834442545.html), [OLED (I2C)](https://www.aliexpress.com/item/1005001581640707.html)
- **Optional Output:** [LED array](https://www.aliexpress.com/item/32273206116.html)

## Software & Usage
The board is controlled using Python and the `gpiozero` library.

### Dependencies
The `gpiozero` library comes pre-installed on modern Raspberry Pi OS images. If you need to install it manually:
```bash
pip install gpiozero
```

### Example: Reading the Soil Moisture Sensor
The following script reads data from an analog soil moisture sensor connected to channel 0 of the MCP3004 ADC. The sensor is powered by GPIO 20.

The original `readADC-ch0.py` has been slightly modified for clarity and to prevent rapid power cycling which might not be ideal for all sensors.

```python
# readADC-ch0.py
# Reads a Capacitive Soil Moisture Sensor v1.2
from gpiozero import MCP3004, LED
from time import sleep

# Vref for the ADC, typically 3.3V on a Raspberry Pi
Vref = 3.3

# Initialize ADC on channel 0 (using SPI device 1)
# Note: SPI device 1 corresponds to CE1 pin.
adc = MCP3004(channel=0, device=1)

# The sensor is powered via GPIO 20
SensorPower0 = LED(20)

# Turn on the sensor before reading
SensorPower0.on()
# Allow sensor to stabilize
sleep(0.1)

try:
    while True:
        # Read the raw ADC value (0 to 1) and scale it
        sensor_value = adc.value
        voltage = sensor_value * Vref

        print(f"Raw Value: {sensor_value:.3f}, Voltage: {voltage:.2f}V")

        # Read every second
        sleep(1)

except KeyboardInterrupt:
    print("\\nCleaning up...")
    SensorPower0.off()

```
To run the example, save it as a Python file (e.g., `read_sensor.py`) and execute:
```bash
python3 read_sensor.py
```

## Circuit Details
The board includes a Zener diode for voltage regulation. You can explore a simulation of the constant voltage circuit here:
[Zener Diode Circuit Simulator](http://www.falstad.com/circuit/circuitjs.html?ctz=CQAgjCAMB0l3BWEB2WZIICxgEwGZMA2QgDmRMJAUqQUioFMBaMMAKAJAC8GA7BgE5M8w8OGjIwmPAhwkwATjno4OZsigg80BArxhkeQ4QUIzkZEjxRYkdly15Kcko8phC9az35CReNgB3N3BPEGx3MMg2ARAcZBwtRPjEj3p6FWiAN3A5JLiE-Izw4sxNGAQ2AAdwj1D6TAVI4vTqgtSwtPqxVuDcVzxUvJcoINzXEZS4kldo4KmRvCdp2bGl5xnajdX5wq717ujYiO6TkYz4aIB7cJBCMobIBVckGAgMthuke81MJ5ebBAgZ8tHcHiUFApwOlbPocEhkqCAkA)
