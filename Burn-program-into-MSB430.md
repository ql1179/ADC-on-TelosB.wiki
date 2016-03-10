`make TARGET=sky savetarget` (This save the target for any future compilations) 

`make hello-world.upload` (This will upload the code on the Tmote Sky)
 
`make login` (This will enable us to view the output. If permission error occurs, use sudo command at the beginning) 

OR

`make TARGET=sky MOTES=/dev/ttyUSB0 hello-world.upload login nodeid=33`

Find the attached file for Makefile.

The legal program to be burned into the board should be as follows.

`PROCESS(adc_acq,"ADC Acquisition");`

`AUTOSTART_PROCESSES(&adc_acq);`

`PROCESS_THREAD(adc_acq,ev,data) {`

   `PROCESS_BEGIN();`
   
    // codes

   `PROCESS_END(); }`

 

