Welcome to the LogiPi-SDRAM-Interface wiki!

Reads and writes serial data through the Raspberry Pi SPI interface to SDRAM on board the LogiPi.  

Automatically increments the Column, Row and Memory Bank.  

The SDRAM addressing is configured in swing buffer mode as follows

             |  Reading  |   Writing  |
 Memory Bank |   00      |     10     |
 Memory Bank |   01      |     11     |
 Memory Bank |   10      |     00     |
 Memory Bank |   11      |     10     |

Tested successfully at 32Mb/s throughput.

A very simple c app that reads from dataFile.dat and generates serial SPI data is included. I offer no guarantees on the quality of the c code. 