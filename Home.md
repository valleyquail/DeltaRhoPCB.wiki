Welcome to the DeltaRhoPCB wiki!

This board is meant to be used as a platform for swarm robotics. The initial intent is to use the board with 3-wheeled omnidirectional delta-rho robots, but in theory, the board can support any number of configurations depending on how the software is programmed. However, the main support and firmware (linked at the bottom) are under the assumption of using the board in a delta-rho configuration.
 The board itself supports the following features:


## Hardware
* Input voltage between 6V and 11V as VCC
* Central ESP32-S3-Wroom-1 processor meant for the primary/auxiliary control of the robot
* An ICM-20948 9-DOF IMU
* A client rp2040 connected to the ESP32-S3 for dedicated motion control on core 1
  * The second core is meant to be used for DSP on the IMU, but depending on implementation, it could be used for other purposes
* 6 dedicated motor ports for brushed DC motors with encoders using JST-ZH connectors
* Support for the ESP32-CAM module for computer vision integration
* Support for a direct connection to a Raspberry Pi to the ESP32-S3

## Communication
* An I2C port available on the ESP32-S3
* An SPI port on the ESP32-S3 with Handshake and a connection to VCC and +3.3V 
* An I2C port available on the rp2040
* Communication between the ESP32-S3 and the rp2040 through a serial line
* Communication between the ESP32-S3 and the ESP32-CAM using an SPI and a Handshake allowing at minimum 64 bytes of information to be 
sent at once
* Communication between the ESP32-S3 and the Raspberry Pi port through an SPI Connection
* Wifi and Bluetooth support through the ESP32-S3-Wroom-1 chip
* Serial Wire Debug for the rp2040   
* Wifi and Bluetooth support through the ESP32-S3

## Power Estimates:
* The ESP32-S3 draws between 100mA and 300mA depending on Wifi Usage at 3.3V
* The rp2040 draws approximately 80mA at 3.3V
* The Raspberry Pi needs a consistent power supply of 2 amps at 5V
* The IMU needs a negligible amount of power
* The ESP-CAM draws a similar amount of power to the ESP32-S3
