Our aim is to read external sensor data (in our case it is Ampy Move voltage output) via ADC on the TelosB(Tmote Sky) board.

Firstly, we try to read an internal sensor on the board, for instance, the light sensor. Key codes are as follows.

`SENSORS_ACTIVATE(light_sensor);`

`val = light_sensor.value(LIGHT_SENSOR_TOTAL_SOLAR);`

`SENSORS_DEACTIVATE(light_sensor);`

It is quite straightforward. We only need to include the driver of the light sensor, which is `/platform/sky/light-sensor.c`. In this driver, a sensor structure `light_sensor` as well as three methods, value, configure, status are defined. 

In order to read external sensor data, we need to write our own driver for the ADC input. The method codes are simple. We only need to specify the input channel as well as the input reference for the ADC.

The input channel is designated to be channel 0, which is PIN 3 on 10-PIN input block. Please check Tmote Sky Datasheet P21 for PIN layout details.

The input reference is set to be external reference, which is the battery voltage. `#define INPUT_REFERENCE SREF_0`. Please check MSP430x1xx Family User's Guide Section 17.3 for ADC control register details.

Then we can import `adc-sensor.c` and `adc-sensor.h` into the contiki source under `/platform/sky`, and write the ADC sensor reading code.
