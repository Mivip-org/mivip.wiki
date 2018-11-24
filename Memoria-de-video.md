![](https://user-images.githubusercontent.com/31870298/48855997-09ca5d80-ed94-11e8-9e06-00e17afa2b85.png)    
Los procesadores mivip cuentan con una memoria RAM de 256 bytes. Sus últimos 25 bytes (desde `0xe7` hasta `0xff`) están dedicados a una memoria de video interna. Una línea estándar VGA tiene 25 carácteres, por lo tanto, la memoria de video alcanza para representar un línea estándar monocroma.

## Funciones
La función principal de la memoria de video es almacenar en ella valores hexadecimales de caracteres ASCII (incluyendo los extendidos) que luego pueden ser mostrados en algún dispositivo de visualización (como una pantalla LCD).

La memoria de video, en el emulador mivip, también se muestra automáticamente en pantalla cada vez que una posición de la misma se ve afectada por alguna operación.

## Limitaciones
Los programas para el MVP-909 se cargan en memoria RAM. Si el programa tiene un tamaño mayor o igual a 231 bytes empezará a ocupar la memoria de video y, si esta se sobreescribe, afectará al funcionamiento del programa.

## Véase también
1. [Memorias](https://github.com/Mivip-org/mivip/wiki/Memorias)