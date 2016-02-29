`make TARGET=sky savetarget` (This save the target for any future compilations) 

`make hello-world.upload` (This will upload the code on the Tmote Sky)
 
`make login` (This will enable us to view the output. If permission error occurs, use sudo command at the beginning) 

OR

`make TARGET=sky MOTES=/dev/ttyUSB0 hello-world.upload login nodeid=33`

Find the attached file for Makefile.


