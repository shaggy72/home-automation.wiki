Firmware: https://github.com/stefanbode/Sonoff-Tasmota
# Flash
* Download and extract firmware
* Open folder in Platformio
* Edit /sonoff/sonoff_template.h
   - find the section "Sonoff Dual R2"
   - replace "GPIO_KEY1, // GPIO10 Button on casing" with "0, // GPIO10 Button on the casing"
* Edit /sonoff/my_user_config.h
   - fill in SSID and MQTT credentials
* Delete platformio.ini
* Rename platformio.ini_new to platformio.ini
* Edit platformio.ini
   - find upload_port = COM5
   - replace with proper COM port (eg. /dev/cu.usbserial-A105BLNZ)
   - you can find this via PlatformIO > List Serial Ports
* If flashing is succesfull open the serial monitor (PlatformIO > Serial Monitor)
# Config
* Browse to the IP-adress of the device
* Configuration > Configure Module
   - Module type: 39 Sonoff Dual R2
   - GPIO 0: 17 Button1
   - GPIO 9: 18 Button2
* Configuration > Configure MQTT
   - Topic: see Google sheets
* Go to Console
   - SETOPTION80 1 (Enable shutter support)
   - SETOPTION14 1 (Set interlock mode for all relays)
   - SETOPTION81 1 (enable INTERLOCK SPLIT)
   - SETOPTION19 1 (Enable Home-Assistant automatic discovery)
   - SHUTTEROPENDURATION 50
   - SHUTTERCLOSEDURATION 48
   - PowerRetain 0
   - ButtonRetain 0
   - SwitchRetain 0
   - you can define SWITCH1 and SWITCH2 to manually control the shutter. Please be aware that it might require to set SWITCHMODE1 4 and SWITCHMODE2 4 (inverse follow) to get a proper behavior
# Wiring
   - Connect Button0 on the circuitboard to OPEN the blinds
   - Connect Button1 on the circuitboard to CLOSE the blinds
   - Connect the brown wire to L OUT 0
   - Connect the black wire to L OUT 1
   - Connect the blue wire to N
   - Connect the power to L IN and N