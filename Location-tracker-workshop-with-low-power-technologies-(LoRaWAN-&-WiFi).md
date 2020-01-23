For the location tracker workshop please follow the instructions below (homework)

Starting up the Arduino Environment and login (HOMEWORK)
You may skip this step if you have:
● Arduino installed with ESP8266 support (Arduino version 1.8.9)
● LMIC ‘Charles’ version installed
● Account made on The Things Network (please do this well before. There is a waiting period)
	https://thethingsnetwork.org
● Account made on LoRaCLOUD (please do this well before. There is a waiting period)
	https://www.loracloud.com
● Account made on FRED (for NODE-RED)
	https://fred.sensetecnic.com
● Account made on HERE developers portal(for WiFi geolocation services)
	https://developer.here.com

Arduino
Install this version of arduino: https://www.arduino.cc/en/Main/OldSoftwareReleases#previous
(1.8.9)
Setup the Arduino Environment. To use the ESP8266 we need the ESP toolchain. Installation
instructions can be found here: https://github.com/esp8266/Arduino/

Installing with Boards Manager
Starting with 1.6.4, Arduino allows installation of third-party platform packages using
Boards Manager. We have packages available for Windows, Mac OS, and Linux (32 and
64 bit).
● Install the current upstream Arduino IDE at the 1.8 level or later. The current version is at the Arduino website .
● Start Arduino and open Preferences window.
● Enter http://arduino.esp8266.com/stable/package_esp8266com_index.json into Add
itional Board Manager URLs field. You can add multiple URLs, separating them with
commas.
● Open Boards Manager from Tools > Board menu and install esp8266 platform (and don't
forget to select your ESP8266 board from Tools > Board menu after installation).
Close your Arduino IDE software. Remove (if already installed) the current LMIC library. We will use
the ‘Charles’ version of the library. This one is compatible with your other projects, but has some
special functionality needed for the WeMos LoRa board (supporting one input pin for the three DIO
pins).

Download the new library and install the .zip file with library manager:
1. Goto https://github.com/ch2i/arduino-lmic or https://github.com/turtlecrazy/WorkshopLocationWiFiLoRaWAN2020/
2. Choose ‘Clone or download’ 
3. Download ZIP
4. Mark the location
5. Go to Arduino IDE
6. Select ‘Sketch->Include Library->Add .ZIP Library’
7. Select the downloaded Arduino-lmic-master.zip file from your download location

Change the ‘lmic_project_config.h’ file in the project_config folder (remove the remark from
CFG_eu868 and add them to CFG_us915):
//#define CFG_us915 1
#define CFG_eu868 1
#define CFG_sx1276_radio 1

The Things Network account
To use the Things network data dashboard. dashboard, you need a The Things Network account. You can create an account here: https://account.thethingsnetwork.org/users/login .

You can also create an application in which we will later add devices

LoRaCloud:
After obtaining login information from https://www.loracloud.com/ you can apply for “token keys” 
From geolocationtoken management. You need these keys in this workshop.

FRED:
FRED is for running Node-red. You need this login to so some codeless programming. You can ask for a login at:
https://fred.sensetecnic.com and make an node-red instance

HERE:
HERE is for asking yourself where you are… (HERE);-) You can apply for a 
login at: https://developer.here.com
In the right top corner where your initials of your username are shown you can use the 
dropdown menu to go to projects and make a fremium project. 

Create a REST API key. You need this Key and APP ID during the workshops