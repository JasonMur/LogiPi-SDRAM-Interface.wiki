Welcome to the LogiPi-SDRAM-Interface wiki!

Reads and writes serial data through the Raspberry Pi SPI interface to SDRAM on board the LogiPi.  

Automatically increments the Column, Row and Memory Bank.  

The SDRAM addressing is configured in swing buffer mode so when reading from Memory Bank 00 it will be writing to Memory bank 10 etc.

Tested successfully at 32Mb/s throughput.

A very simple c app that reads from dataFile.dat and generates serial SPI data is included. I offer no guarantees on the quality of the c code. 