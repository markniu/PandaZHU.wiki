
1. [Install Platformio and Vscode](https://marlinfw.org/docs/basics/install_platformio_vscode.html)

2. Download [PandaZHU marlin source code](https://github.com/markniu/PandaZHU) this code is based on the marlin2.0.8.

3. Opening marlin source code in VScode with Platformio

4. Choose the esp32 list and click build,download [esp32-hal-uart.c](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/esp32-hal-uart.c) and replace the esp32-hal-uart.c in your computer path, 

   `%HOMEPATH%\.platformio\packages\framework-arduinoespressif32@3.10004.210126\cores\esp32`

then build again.

5. Connect pandaZHU board to your computer with a micrusb line, make sure there is a SD card in the slot and no serial/uart touch screen connected.
Click to upload as shown below. 

![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/80644.jpg)