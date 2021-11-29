<img  width="500" src="https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/laser1.jpg"/> 

## Install Grbl firmware
1. [Install Platformio and Vscode](https://marlinfw.org/docs/basics/install_platformio_vscode.html)

2. Download [Grbl_Esp32-main source code](https://github.com/markniu/PandaZHU) this code is based on the Grbl_Esp32.

3. Opening folder "Grbl_Esp32-main" with VScode Platformio

4. Build project by click the Bee icon--> release--> Build.

5. Flash firmware with microUSB: Connect pandaZHU or pandaM4 board to your computer with a microusb line,install [CH340G USB driver](http://www.cazda.com/en/ch340-340g-341-type-chip-drivers/) , make sure there is a SD card in the slot(use the sd card detection pin(GPIO2) as firmware Download boot mode) and no serial/uart touch screen connected.Then Click to upload.


## Wiring

<img  width="1024"  src="https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/laser.jpg"/> 


## Laser cut with PC

1. Download and install LaserGBL from https://lasergrbl.com/ 

2. Connect to board

3. Open and choose one picture which you want to cut

4. Click Run button

<img  width="500"  src="https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/63111.jpg"/> 







