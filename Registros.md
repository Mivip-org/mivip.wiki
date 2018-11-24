![](https://user-images.githubusercontent.com/31870298/48855997-09ca5d80-ed94-11e8-9e06-00e17afa2b85.png)    
Los procesadores y microcontroladores mivip cuentan únicamente con 6 registros, cinco de ellos de propósito general y un contador de programa. Los procesadores mivip no cuentan con un registro acumulador (A).

## Largo de los registros
Todos los registros mivip son de 8 bits. Se planea implementar dos registros adicionales de 1 bit.

## Lista de registros
### Registros de propósito general
Los registros de propósito general (GPR, por sus siglas en inglés) son:
+ A0
+ B1
+ C0
+ D1
+ Y0

Estos registros permiten almacenar el resultado de operaciones aritméticas, posicones de memoria, valores arbitrarios, etc.

### Contador de programa
El contador de programa siempre apunta a la dirección en memoria de la instrucción que se está ejecutando. Se puede identificar como `PC`.

## Véase también
1. [Conjunto de instrucciones](https://github.com/Mivip-org/mivip/wiki/Conjunto-de-instrucciones)
2. [Diccionario hexadecimal](https://github.com/Mivip-org/mivip/wiki/Diccionario-hexadecimal)