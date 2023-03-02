CPU memory is addressed as 4 x 16k banks

Each bank can mapped to one of 256 x 16k virtual banks

The 512k Flash ROM occupies virtual banks 0-31
The 512k RAM occupies vitual banks 32-63

To set the mapping for a given physical bank, write the required virtual bank number to:

|IO Port	| Physical Bank |
|---------------|-------------- |
| 070h	|  0:   0000h - 3fffh   |
| 071h  |  1:   4000h - 7fffh  |
| 072h	|  2:   8000h - bfffh | 
| 073h	|  3:   c000h - ffffh  |


Note that on reset, bank mapping is disabled. CPU addresses map to the start of the Flash ROM. 

To enable bank mapping, write:

| IO Port	| Value |
|---------------|--------|
| 074h  	|  0:   Mapping disabled |     	
| |  1:   Mapping enabled |

