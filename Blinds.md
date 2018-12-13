Firmware: https://github.com/stefanbode/Sonoff-Tasmota
# Flash
* Download and extract
* Open folder in Platformio
* Edit /sonoff/sonoff_template.h
   - find the section "Sonoff Dual R2"
   - replace "GPIO_KEY1, // GPIO10 Button on casing" with "0, // GPIO10 Button on the casing"
* Edit /sonoff/my_user_config.h
   - fill in SSID and MQTT
* Delete platformio.ini
* Rename platformio.ini_new to platformio.ini
* Edit platformio.ini
   - find upload_port = COM5
   - replace with proper COM port (eg. /dev/cu.usbserial-A105BLNZ)