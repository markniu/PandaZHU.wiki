
1. [Install Platformio and Vscode](https://marlinfw.org/docs/basics/install_platformio_vscode.html)

2. Download [PandaZHU marlin source code](https://github.com/markniu/PandaZHU)

3. Opening marlin source code in VScode with Platformio

4. Choose the esp32 list and click build,download [esp32-hal-uart.c](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/esp32-hal-uart.c) and replace the esp32-hal-uart.c in your computer path, 

  Windows: `%HOMEPATH%\.platformio\packages\framework-arduinoespressif32@3.10004.210126\cores\esp32`

5. Upload as the following image. before upload you need to connect board to your computer with micrusb line and make sure there is a sd card in the slot and no serial touch screen connected.
![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/80644.jpg)