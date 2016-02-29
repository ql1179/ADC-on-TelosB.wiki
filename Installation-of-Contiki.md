http://anrg.usc.edu/contiki/index.php/Installation

No need to use VMplayer and InstantContiki if your OS is Linux.

Just do the following.

Download contiki-2.7.zip from http://downloads.sourceforge.net/project/contiki/Contiki/Contiki 2.7/contiki-2.7.zip 

`git clone git://github.com/contiki-os/contiki.git contiki`

and 

Install the toolchains

`sudo apt-get install build-essential binutils-msp430 gcc-msp430 msp430-libc msp430mcu mspdebug binutils-avr gcc-avr gdb-avr avr-libc avrdude openjdk-7-jdk openjdk-7-jre ant libncurses5-dev`

When working with a 64-bit virtual machine, you may run into problems with the `serialdump-linux` executable because it may have been compiled for 32-bit machines. Install the following package to fix this issue.

`sudo apt-get install lib32ncurses5`

`serialdump-linux` is to collect data from USB
