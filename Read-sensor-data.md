Our aim is to read external sensor data (in our case it is Ampy Move voltage output) via ADC on the TelosB(Tmote Sky) board.

Firstly, we try to read an internal sensor on the board, for instance, the light sensor. Key codes are as follows.

`#include dev/light-sensor.h`

`SENSORS_ACTIVATE(light_sensor);`

`val = light_sensor.value(LIGHT_SENSOR_TOTAL_SOLAR);`

`SENSORS_DEACTIVATE(light_sensor);`


