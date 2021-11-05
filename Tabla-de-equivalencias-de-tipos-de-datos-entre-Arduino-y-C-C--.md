| Arduino|     C/C++   |stdint.h|profundidad| signado |     desde    | hasta |
| ------ | ----------- | ------ | --------- | ------- | ------------ | ------------ |
|  byte  |     char    |uint8_t |   8-bit   |sin signo|       0      |      255     |
|    -   | int, short  |int16_t |  16-bit   |con signo|   -32.768    |    32,767    |
|  word  |unsigned int |uint16_t|  16-bit   |sin signo|       0      |    65.535    |
|    -   |     long    |int32_t |  32-bit   |con signo|-2.147.483.648| 2.147.483.647|
|    -   |unsigned long|uint32_t|  32-bit   |sin signo|       0      | 4.294.967.295|

[Referencia](https://forum.arduino.cc/t/is-uint8_t-equivalent-to-byte-etc/201618/2)