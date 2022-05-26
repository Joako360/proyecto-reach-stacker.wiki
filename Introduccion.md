Lenguaje: C/C++ 

Dialecto: Arduino
***
### Convención de nombres:
* Preferiblemente el nombre debe estar en español.
* Variables: Comienzan con minuscula. Si es una frase, la primera palabra comienza con minuscula y las demas con mayuscula, todo junto sin guiones bajos.
```C
int varEjemplo;
```
* Funciones: Comienzan con mayuscula. Si es una frase, cada palabra comienza con mayuscula, todo junto sin guiones bajos.
```C
int SumEnteros(int a, int b);
```
* Clases (definicion): Igual que las funciones.
```C++
class Ejemplo{
  /*Metodos y Atributos
  */
};
```
* Objetos (implementacion): Igual que las variables.
```C
Ejemplo ej1;
```

### Reglas:

* Los archivos .h y .cpp que sean incluidos en un .ino deben ir en la misma carpeta. Pueden haber subcarpetas dentro, que contengan otro archivo .ino de ejemplo o de prueba. Luego la directiva de inclusion queda `#include subcarpeta/header.h`
* En los archivos .h comienzan con las directivas de compilación condicional. 
```C
#ifndef HEADER_H
#define HEADER_H
 /*codigo*/
#endif
```
Se definen las constantes. 
```C
# define PI 3.14159
```
Se incluyen las librerías necesarias. 
```C
# include <Arduino.h>
```
Se declaran variables con extern delante del tipo. 
```C
extern int idx;
```
Se escriben las cabeceras de las funciones.
```C
int suma(int a, int b);
```
* En los archivos .cpp se comienza incluyendo su propia cabecera,
```C
#include "header.h"
```
 luego se vuelven a declarar las variables esta vez sin extern delante. 
```C
int idx;
```
Se definen las funciones de la cabecera.
```C
int suma(int a, int b){
  /*codigo*/
  return a+b
}
```
* Los archivos .ino seran compilados al microcontrolador. En estos estan las funciones `void setup()` y `void loop()`. Se incluyen solo las cabeceras que sean necesarias. 