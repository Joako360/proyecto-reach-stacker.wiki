# Problema

Tengo una variable Int, de dos bytes de tamaño, pero necesito dividirla en 2 bytes por separado para poder transmitirlo, y luego poder, leyendo los dos bytes, volver a armar el Int original.
```C++
int valor = 522;  // 0000 0010 0000 1010 (entero de 2 bytes)
byte superior = byteSuperior(valor);  // 0000 0010
byte inferior = byteInferioror(valor);  // 0000 1010
...
int valorRestaurado = bytesToInteger(superior, inferior); // 522
```
# Primer propuesta
```C++
int variable = 20;
char parteBaja = (char) 0x00FF & variable;
char parteAlta = (char) 0x00FF & (variable >> 8); //Desplazamos los 8 bits más significativos a una posición menos significativa introduciendo 0s por la izquierda
```
Haciendo un OR de la parte alta desplazada 8 bits con la parte baja obtendríamos el valor inicial.
```C++
int variableReconstruida = (int) ((parteAlta << 8) | parteBaja);
```
# Solucion final
```C++
// Macros
#define INT_A_DBYTE(data0, data1, valor) data0 = (unsigned char) 0x00FF & valor; data1 = (unsigned char) 0x00FF & (valor >> 8); // Macro para separar un entero en dos bytes
#define DBYTE_A_INT(data0, data1, rearmado) rearmado = (unsigned short) (data1 << 8 | data0); // Macro para unir dos bytes en un entero
```
[Referencia](https://entredesarrolladores.com/3248/c%C3%B3mo-dividir-un-int-en-dos-bytes-en-c)