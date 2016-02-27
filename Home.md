Welcome to the LogiPi-SDRAM-Interface wiki!

Reads and writes serial data through the Raspberry Pi SPI interface to SDRAM on board the LogiPi.  

Automatically increments the Column, Row and Memory Bank.  

The SDRAM addressing is configured as a swing buffer 

Tested successfully at 30Mb/s throughput.

A very simple c app that reads from dataFile.dat and generates serial SPI data is included. I offer no guarantees on the quality of the c code. 