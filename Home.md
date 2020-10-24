# Welcome to the vehicle-systems-2-project wiki!

## Project Description

During the course offered at LTU (E0009E) Vehicle Systems 2
I decided to take a closer look at the data displayed in the dashboard of vehicles.

So with my knowledge of the web and different engineering technologies integrated there, I put some nice data together (mostly out-sourced other programmers) to good usage.

I display speed, acceleration, air pressure, temperature, location, maps and even the lift- and weight-capacity of the vehicle.

All and all, it is a nice set of features for a modern car.

It is all displayed in the web however so it's considered a emulator and not a real vehicle.

### Project Requirements

The course requires you to go deeper into areas such that are affected by microcontrollers.

We have to learn and show our understanding in ther following areas also 

* ADC
* USART
* GPIO
* Interurpts
* PWM
* CAN

To get this task done I work through an ARM-based environment.
It offers me plenty of tools to connect the components as a mind-map. Before actually starting to connect them IRL.

*I use Visual Studio as an IDE.
*I also have the drivers, libraries and other frameworks required to get the project finished.

I finish the project with a real-world part. Where all the components are displayed. However the primary work is done on the web.

### Programming languages
* C++/C
* PHP
* JavaScript

### Code sample ( JavaScript ) 
```
var programmaticSlider = new google.visualization.ControlWrapper({
 'controlType': 'CategoryFilter'
 'containerId': 'programmatic_control_div',
 'options': {
  'filterColumnLabel': 'Modify the data',
  'ui': {'labelStacking': 'vertical' }
 }
});
```

### Code sample ( C ) 
```
#include <analogin.h>
#include <pwmout.h>
#include <spi.h>
#include <batteryservice.h>
#include <can.h>
#include <interruptin.h>
#include <lowpowertimer.h>
#include <chrono>
#include <stdio.h>
#include <i2c.h>

#define VEHICLE_SYSTEMS 1
#define HZ 1
void gwf();
int main(){
// Check the temperature by accessing one of the analog pins
AnalogIn tmp(PinName pin);
PwmOut pwm(PinName pin);
SPI(PinName mosi, PinName, miso, PinName sclk, PinName NC);
BatteryService(BLE &_ble, uint8_t level);
CAN(PinName rd, PinName td);
printf("Current temperature is : %f", tmp.read());
// Make the PWM LED light every 10 seconds
pwm.period(10);
// Work with SPI
SPI.frequency(HZ);
SPI.write(0x00);
// Retreive battery info from the device
BLE ble;
uint8_t battery;
printf("%s", BatteryService(ble, battery));
// CAN
CAN();
CanMessage msg;
CAN.write(msg(0, 0, 1);
// Interruptions...
void cb_fun(void){printf("%s", "Event occurred");}
InterruptIn interrupt(PinName pin);
interrupt(pin).read();
interrupt(pin).rise(&cb_fun);
// Timer info
Timer timer();
timer.start();
printf("%s", timer.read());
timer.stop();
// Display date and time
printf("Current time in hours is : %d\n", std::chrono::hours);
printf("Current time in minutes is : %d\n", std::chrono::minutes);
printf("Current time in seconds is : %d\n", std::chrono::seconds);
// I2C
I2C itwoc(PinName sda, PinName scl);
itwoc.frequency(HZ);
char address = 0x00;
char data[2];
itwoc.read(address, data, 2);
}
```

### Code sample ( PHP )
```
include 'file'
class Vehicle_Systems{
 public function __construct(){}
 public function soon_done(){
  return "Soon done.";
 }
 public function GWF(){
  echo "So, this project needs to be finished in days.";
  printf("%s", soon_done());
 }

public function Convert_Hex(hex){
 hex = 0xFF;
 return hexdec(hex);
}

}
```

 ### Links
[STMicroelectronics / C drivers ( Pressure sensor )](https://github.com/STMicroelectronics/STMems_Standard_C_drivers/tree/master/asm330lhh_STdC)

[STMicroelectronics C Driver ( Accelerometer ) ](https://github.com/STMicroelectronics/STMems_Standard_C_drivers/tree/master/lps33k_STdC)

### Ackreditations

Thanks to codes/references provided by
[PHP](https://php.net)
[CPP Reference](https://cppreference.com)
[Microsoft Docs](docs.microsoft.com)
[Javascript](https://javascript.com)
[Google](https://developer.google.com)
[Mozilla Reference](https://developer.mozilla.org)
[Visual Studio 2019](https://microsoft.com)