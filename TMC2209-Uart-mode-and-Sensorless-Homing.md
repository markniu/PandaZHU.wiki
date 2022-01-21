
## Uart mode

 ### Wiring 
 [MKS/Two tree TMC2209 driver](https://github.com/makerbase-mks/MKS-StepStick-Driver/tree/master/MKS%20TMC2209/MKS%20TMC2209%20V2.0_001)

 [TMC2209 datasheet](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC2209_Datasheet_V103.pdf) 

 ### Hardware configure
 Plug in jumppers on the driver MS1 MS2 MS3 in different orders to set as different address as shown picture below.

![tmc220](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/526105252.jpg) 

![tmc220](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/esp/uartmode.jpg) 
 ### Configure Marlin for TMC2209  
1.Configure the address setting is in the Configuration_adv.h
```c
   /**
   * Four TMC2209 drivers can use the same HW/SW serial port with hardware configured addresses.
   * Set the address using jumpers on pins MS1 and MS2.
   * Address | MS1  | MS2
   *       0 | LOW  | LOW
   *       1 | HIGH | LOW
   *       2 | LOW  | HIGH
   *       3 | HIGH | HIGH
   *
   * Set *_SERIAL_TX_PIN and *_SERIAL_RX_PIN to match for all drivers
   * on the same serial port, either here or in your board's pins file.
   */
  #define  X_SLAVE_ADDRESS 0
  #define  Y_SLAVE_ADDRESS 1
  #define  Z_SLAVE_ADDRESS 2
  //#define X2_SLAVE_ADDRESS 0
  //#define Y2_SLAVE_ADDRESS 0
  //#define Z2_SLAVE_ADDRESS 0
  //#define Z3_SLAVE_ADDRESS 0
  //#define Z4_SLAVE_ADDRESS 0
  #define E0_SLAVE_ADDRESS 3
  //#define E1_SLAVE_ADDRESS 0
  //#define E2_SLAVE_ADDRESS 0
  //#define E3_SLAVE_ADDRESS 0

```

2. Edit the "Configuration.h", enable the sensorless homing and X/Y driver type is TMC2209.

before:
```c
#define X_DRIVER_TYPE  A4988 
#define Y_DRIVER_TYPE  A4988 
```
after:
```c
#define X_DRIVER_TYPE  TMC2209  
#define Y_DRIVER_TYPE  TMC2209 
```
3. make sure the baudrate to 115200

```c
#define BAUDRATE 115200
```
## Sensorless Homing
4. and then if you want run in Sensorless Homing, please enable it in Configuration_adv.h

before:
```c
//#define SENSORLESS_HOMING // StallGuard capable drivers only

```
after:
```c
#define SENSORLESS_HOMING // StallGuard capable drivers only

```

### FAQ：
```c
Testing X connection... Error: All LOW
Recv: Testing Y connection... Error: All LOW
Recv: Testing Z connection... Error: All LOW
Recv: Testing E connection... Error: All LOW
```
The reason of this TMC Error message is that with write only access to TMC, and there is no RXD connection in the hardware. So that's normal.

### Have fun!

[sensorless homing video](https://youtu.be/tdydrs8dMhk)
