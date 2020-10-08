## 1.Overview

  OpenNCC DK is an open source programmable AI camera equipped with Intel Movidius Myriad X Visual Processing Unit (VPU). It is a low-power system-on-chip (SoC) used for deep learning and other artificial intelligence vision application acceleration for drones, smart cameras, VR/AR and other devices. Under the same power consumption conditions, the performance of the deep neural network (DNN) provided by Myriad X is ten times that of Myriad 2. Based on the theoretical 4+ TOPS computing power of Myriad X, the DNN peak throughput of more than one trillion times per second (TOPS) is reached.

    OpenNCC DK is composed of SENSOR board and CORE board, equipped with 2MP pixel sensor. OpenNCC DK's CORE board uses the CSI_MIPI_RX 4lane interface to exchange data with the CORE board. The maximum sensor resolution is 20M@30fps, and it also supports 3D modules and infrared modules. CORE board output interface USB2.0/3.0, equipped with 4G/8G/16G LPDDR4, 16M SPI FLASH.
![](https://cn.eyecloud.tech/redmine/system/rich/rich_files/rich_files/000/000/127/original/OpenNCC%20DK%20.png)

## 2.Hardware specifications
* Lens：
![](https://cn.eyecloud.tech/redmine/system/rich/rich_files/rich_files/000/000/193/original/M12-6IR%283MP%29-C2-2019.jpg)

* Module board：OpenNCC CM2
       Sensor ：SC2232H
       Resolution ：1920*1080（2MP）
       Frame rate ：30fps
       Sensor size ：1/2.9
![](https://cn.eyecloud.tech/redmine/system/rich/rich_files/rich_files/000/000/129/original/OPENNCC%20SC2232H%20.png)

* SoM board:
      Structure size: 38mm*38mm (standard 38*38 board, space spacing 34mm)
![](https://cn.eyecloud.tech/redmine/system/rich/rich_files/rich_files/000/000/069/original/OpenNCC_DIM.jpg)

* Interface definition:
    USB interface: TYPE C (insert the picture to indicate the insertion direction, this direction supports USB3.0)
![](https://cn.eyecloud.tech/redmine/system/rich/rich_files/rich_files/000/000/071/original/OpenNCC_USB%20TYPE%20C.jpg)

* FPC seat interface definition:

|   | No. | Pin definition | description                            | Electrical characteristics |
| -- | --- | -------------- | -------------------------------------- | -------------------------- |
| J3 | 1   | VDD_5V         | 5V Power Output                        | Output current≤1A        |
|    | 2   | VDD_5V         | 5VPower Output                         |                            |
|    | 3   | VDD_5V         | 5VPower Output                         |                            |
|    | 4   | GND            | Ground                                 | /                          |
|    | 5   | GND            | Ground                                 | /                          |
|    | 6   | GND            | Ground                                 | /                          |
|    | 7   | CAM_A_AUX      | General GPIO                           | 1.8V                       |
|    | 8   | CAM_A_RST      | General GPIO/Reset                     | 1.8V                       |
|    | 9   | I2C1_SCL       | I2C Clock line                         | 1.8V                       |
|    | 10  | COM_IO1        | General GPIO                           | 1.8V                       |
|    | 11  | CAM_A_CLK      | General GPIO/Clock                     | 1.8V                       |
|    | 12  | CAM_B_AUX      | General GPIO/Power off                 | 1.8V                       |
|    | 13  | COM_IO2        | General GPIO                           | 1.8V                       |
|    | 14  | CAM_A_PWM/RST  | General GPIO                           | 1.8V                       |
|    | 15  | I2C1_SDA       | I2C data cable                         | 1.8V                       |
|    | 16  | GND            | Ground                                 | /                          |
|    | 17  | CAM_A_D1_P     | MIPI data pair 1 differential signal + | /                          |
|    | 18  | CAM_A_D1_N     | MIPI data pair 1 differential signal - | /                          |
|    | 19  | GND            | Ground                                 | /                          |
|    | 20  | CAM_A_D0_P     | MIPI data pair 0 differential signal + | /                          |
|    | 21  | CAM_A_D0_N     | MIPI data pair 0 differential signal - | /                          |
|    | 22  | GND            | Ground                                 | /                          |
|    | 23  | CAM_A_L_C_P    | MIPI clock line Differential signal +  | /                          |
|    | 24  | CAM_A_L_C_N    | MIPI clock line Differential signal -  | /                          |
|    | 25  | GND            | Ground                                 | /                          |
|    | 26  | CAM_A_D2_P     | MIPI data pair 2 differential signal + | /                          |
|    | 27  | CAM_A_D2_N     | MIPI data pair 2 differential signal - | /                          |
|    | 28  | GND            | Ground                                 | /                          |
|    | 29  | CAM_A_D3_P     | MIPI data pair 3 differential signal + | /                          |
|    | 30  | CAM_A_D3_N     | MIPI data pair 3 differential signal - | /                          |
* Boot Mode Description:

![](https://github.com/EyecloudAi/OpenNCC-SDK/blob/wikidocs/Docs/bootmode.jpg)

* Specifications：

| Size           | 38 mm x 38 mm x 45mm           |
| -------------- | ------------------------------ |
| Weight         | 31 g                           |
| VPU            | Intel Movidius Myriad X MV2085 |
| RAM            | 4Gb                            |
| Data interface | USB Type-C 2.0/3.0             |
| Power          | 5V / 2A                        |
| Camera module  | 2MP Visible light module       |
| Resolution     | 1920 x 1080                    |
| Frame rate     | 30Hz                           |
| FOV (H)        | 50°                           |