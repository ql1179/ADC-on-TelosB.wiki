Our aim is to store sensor readings into a file on the board, and then later output the file via USB connection.

To solve this, we can write two separate codes. The first one is to read the sensor and store the readings, basically using the Coffee CFS. How to read the sensor data can be found [here](https://github.com/ql1179/ADC-on-TelosB/wiki/Read-sensor-data). The second one is to read existing file on the board. We can then simply use "make TARGET=sky login > readings.txt" to get the stored reading.

Both Coffee CFS codes are straightforward, using 'examples/sky/example-coffee.c'.

