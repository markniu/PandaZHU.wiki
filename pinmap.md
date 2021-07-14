Name |  GPIO  ||Name |  GPIO 
--- | --- |---| --- | ---  
X_Endstop | 4 | | Y_Endstop | 35
Z_Endstop | 21 | | SERVO(BLTOUCH PWM) |  0
X_Step | 101 | | X_Dir | 100
Y_Step | 103 | | Y_Dir | 102
Z_Step | 105 | | Z_Dir | 104
E0_Step | 107 | | E0_Dir | 106
E1_Step | 115 | | E1_Dir | 114
E2_Step | 112 | | E2_Dir | 113
E3_Step | 110 | | E3_Dir | 111
E4_Step | 121 | | E4_Dir | 122
XYZE_ENABLE | 128 | |  |
Heater Bed |  109 | |  Heater_Hotend0 |  108
Heater_Hotend1 |  123 || |
Fan0(model) |  118 | | Fan1(model) | 119 
Fan2(Hotend0/E0 Auto) | 120 | |   |   
Bed Thermistor |  36 | | Hotend0 Thermistor |  39
Hotend1 Thermistor | 34  | |  |
Filament Runout |  22 || RGB light|  15
DHT11 | 13  | |  |   
LCD_BTN | 32 | | LCD_BTN1 | 33 
LCD_BTN2 |  25 | | LCD_RS |  27
LCD_ENABLE |  26 | | LCD_D4 |  14
Beeper |  129 || |
SD_MOSI | 23 | | SD_MISO | 19
SD_SCK | 18 | | SDSS | 5
SD_DETECT | 2 | |  |
 
### pins_ESP32.h
```c
#pragma once

/**
 * Espressif ESP32 (Tensilica Xtensa LX6) pin assignments
 */

#include "env_validate.h"

#define BOARD_INFO_NAME "Espressif ESP32"
#define SERVO0_PIN                       0
//
// I2S (steppers & other output-only pins)
//
//#define I2S_STEPPER_STREAM
////#define I2S_WS                                -1
//#define I2S_BCK                               -1
//#define I2S_DATA                              -1

//
// Limit Switches
//
#define X_MIN_PIN                             4
#define Y_MIN_PIN                             35
#define Z_MIN_PIN                             21

//
// Steppers
//
#define X_STEP_PIN                          100+1 
#define X_DIR_PIN                           100
#define X_ENABLE_PIN                         100+24+4
//#define X_CS_PIN                             0

#define Y_STEP_PIN                          100+3
#define Y_DIR_PIN                           100+2 
#define Y_ENABLE_PIN                         100+24+4
//#define Y_CS_PIN                            13

#define Z_STEP_PIN                           100+5
#define Z_DIR_PIN                            100+4
#define Z_ENABLE_PIN                         100+24+4
//#define Z_CS_PIN                             5  // SS_PIN

#define E0_STEP_PIN                          100+7
#define E0_DIR_PIN                           100+6
#define E0_ENABLE_PIN                        100+24+5
//#define E0_CS_PIN                           21

#define E1_STEP_PIN                          100+8+7
#define E1_DIR_PIN                           100+8+6
#define E1_ENABLE_PIN                        100+24+5

#define E2_STEP_PIN                          100+8+4
#define E2_DIR_PIN                           100+8+5
#define E2_ENABLE_PIN                        100+24+5

#define E3_STEP_PIN                          100+8+2
#define E3_DIR_PIN                           100+8+3
#define E3_ENABLE_PIN                        100+24+5

#define E4_STEP_PIN                          100+16+5
#define E4_DIR_PIN                           100+16+6
#define E4_ENABLE_PIN                       100+24+5


//
// Temperature Sensors
//
#define TEMP_0_PIN                            39  // Analog Input
#define TEMP_BED_PIN                          36  // Analog Input

//
// Heaters / Fans
//
#define HEATER_0_PIN                           100+8
#define FAN_PIN                                 100+16+2
#define HEATER_BED_PIN                         100+8+1
#define E0_AUTO_FAN_PIN_ESP      100+16+4
//
// MicroSD card
//
#define SD_MOSI_PIN                           23
#define SD_MISO_PIN                           19
#define SD_SCK_PIN                            18
#define SDSS                                   5
//#define USES_SHARED_SPI                           // SPI is shared by SD card with TMC SPI drivers

#define BEEPER_PIN                  100+24+5//    PB5
#define BTN_ENC                     32//   106

#define BTN_EN1                      33//    105
#define BTN_EN2                       25//     104

#define LCD_PINS_RS                     27
#define LCD_PINS_ENABLE                26
#define LCD_PINS_D4                     14
    
    
```


