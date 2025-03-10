# DataLogger
This program runs four sensors and saves the measurement data as a file.
* Autonics E40S6-360-3-N-24
* DIMETIX DAN-10-150
* SICK LMS4000 (X2)

![DataLogger.exe](https://github.com/higherlander00/doc/blob/main/DataLogger/DataLogger.jpg)

## [How To Use](README_howto.md)

## DataLogger
Main window

![DataLogger.exe](https://github.com/higherlander00/doc/blob/main/DataLogger/DataLogger.jpg)

## Convert Log (bin -> txt)
Converts logs saved in `.bin` file format to `.txt` file format.

### Select Log
파일 -> 로그 선택

![file_log_select](https://github.com/higherlander00/doc/blob/main/DataLogger/file_log_select.jpg)

![file_log_select_dlg](https://github.com/higherlander00/doc/blob/main/DataLogger/file_log_select_dlg.jpg)

### Convert Log
파일 -> 로그 텍스트로 저장

![file_log_convert](https://github.com/higherlander00/doc/blob/main/DataLogger/file_log_convert.jpg)

![file_log_convert_dlg](https://github.com/higherlander00/doc/blob/main/DataLogger/file_log_convert_dlg.jpg)

## Encoder

## Distance Sensor
### Setting Distance
![settings_distance](https://github.com/higherlander00/doc/blob/main/DataLogger/settings_distance.jpg)

설정 -> Distance -> Port

![settings_distance_port](https://github.com/higherlander00/doc/blob/main/DataLogger/settings_distance_port.jpg)

설정 -> Distance -> Rate (ms)

![settings_distance_rate](https://github.com/higherlander00/doc/blob/main/DataLogger/settings_distance_rate.jpg)

### Start

When you press the **`Start`** button, the device's serial number and measured distance will be displayed.

![distance_start](https://github.com/higherlander00/doc/blob/main/DataLogger/distance_start.jpg)


## 2D Lidar Sensor
### Setting 2D Lidar
![settings_lidar_left](https://github.com/higherlander00/doc/blob/main/DataLogger/settings_lidar_left.jpg)

설정 -> Lidar Left -> IP

![settings_lidar_left_ip](https://github.com/higherlander00/doc/blob/main/DataLogger/settings_lidar_left_ip.jpg)

### Start

When you press the **`Start`** button, the device's name and scan count will be displayed.

![lidar_left_start](https://github.com/higherlander00/doc/blob/main/DataLogger/lidar_left_start.jpg)

## Save Settings
Save the information you set as default settings.

![save_settings](https://github.com/higherlander00/doc/blob/main/DataLogger/save_settings.jpg)

## Start All

You can start and stop all sensors with the **`Start All`** button.

## Save Log

### Setting Log Data Format
![settings_log](https://github.com/higherlander00/doc/blob/main/DataLogger/settings_log.jpg)

설정 -> Log -> Format

![settings_log_format](https://github.com/higherlander00/doc/blob/main/DataLogger/settings_log_format.jpg)

If all sensors are running, you can start to save measurement data with the **`Save Log`** button.

When logging begins, the sensors' Start buttons are disabled.

If you press the **`Save Log`** button again, logging will end with the following message box.

![log_message_box](https://github.com/higherlander00/doc/blob/main/DataLogger/log_message_box.jpg)
