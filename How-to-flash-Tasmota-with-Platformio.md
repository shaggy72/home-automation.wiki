* Download and extract firmware
* Open folder in Platformio
* Edit platformio.ini
   - uncomment the line "env_default = sonoff"
   - find upload_port = COM5
     - replace with proper COM port (eg. /dev/cu.usbserial-A105BLNZ)
     - you can find this via PlatformIO > List Serial Ports
* Edit /sonoff/my_user_config.h
   - fill in SSID and MQTT credentials
* Delete platformio.ini
* Rename platformio.ini_new to platformio.ini
* Edit platformio.ini
   - find upload_port = COM5
   - replace with proper COM port (eg. /dev/cu.usbserial-A105BLNZ)
   - you can find this via PlatformIO > List Serial Ports
* If flashing is succesfull open the serial monitor (PlatformIO > Serial Monitor)