

Config drivers tmc2209: 
* plug in the MS0 and MS1 jumppers
* do not plug in the diag pin of the driver

![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/standmode.jpg)

## 2. connect to LCD128*64:
support 2 type of LCD128*64: 
* Creality UniversalLCD128*64
* RepRapDiscount Full Graphic Smart Controller

### 1)connect to Creality UniversalLCD128*64(ender3 CR-10):
exp1---->exp1

exp2---->exp2

### 2)connect to RepRapDiscount Full Graphic Smart Controller
exp1---->exp1

exp2---->exp2

The notch connectors on this LCD panel are reversed. Cut the notches on the cable and insert them upside down.
<img width="500"  src="https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/reprap.jpg"/> 

### 3)configure
the default is enabled,if not please enable the "REPRAP_DISCOUNT_FULL_GRAPHIC_SMART_CONTROLLER" in the Configuration.h by remove the `//` .

`#define REPRAP_DISCOUNT_FULL_GRAPHIC_SMART_CONTROLLER`

## 3. Fans:

name | Pin|  | gcode control  |
--- | --- | --- | ---  
FAN0 | 	118 |  model cooler | M106: Set Fan Speed 0~255, E.g "M106 P0 S255"
FAN0_5V |  118|  model cooler | same as FAN0,the only different is the power supplay is 5v. 
FAN1 | 	119| the second model cooler | M106: Set Fan Speed 0~255,M107: Fan Off. E.g "M106 P1 S255"
FAN2/FAN_H1| 	120| Extruder cooling fans |it will be opened automatically if the temperature of Hotend0 is higher than 50°C which is configured in the configuration_adv.h.EXTRUDER_AUTO_FAN_TEMPERATURE,E0_AUTO_FAN_PIN_ESP.

```c
#define FAN_PIN                                100+16+2 // this is the FAN0 and FAN0_5V on the board.  M106: Set Fan Speed 0~255, E.g "M106 P0 S255"
#define FAN1_PIN                               100+16+3 // this is the FAN1 on the board.              M106: Set Fan Speed 0~255,M107: Fan Off. E.g "M106 P1 S255"
#define E0_AUTO_FAN_PIN_ESP                    100+16+4 // this is the FAN2 on the board.and used to cool the hotend0.it will be opened automatically if the temperature of Hotend0 is higher than 50°C .

```

![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/0716111629.png)

![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/5090401.jpg)
