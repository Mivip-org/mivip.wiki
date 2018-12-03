![](https://user-images.githubusercontent.com/31870298/48855997-09ca5d80-ed94-11e8-9e06-00e17afa2b85.png)    
Bienvenido al "Diccionario hexadecimal" de Mivip. Este diccionario contiene cada mnemónico de instrucción, cada nombre de registro y cada posición en la memoria de video en los procesadores mivip junto con sus correspondientes valores hexadecimales, octales, binarios y decimales. También se incluye la representación ASCII de cada valor.

## Registros
| Registro | Valor hexdecimal | Valor octal | Valor binario | Valor decimal | Representación ASCII |
|----------|------------------|-------------|---------------|---------------|----------------------|
|    A0    |       0x01       |       1     |    00000001   |       1       |         `SOH`        |
|    B1    |       0x02       |       2     |    00000010   |       2       |         `STX`        |
|    C0    |       0x03       |       3     |    00000011   |       3       |         `ETX`        |
|    D1    |       0x04       |       4     |    00000100   |       4       |         `EOT`        |
|    Y0    |       0x0a       |      12     |    00001010   |      10       |          `LF`        |

## Instrucciones
| Instrucción | Valor hexdecimal | Valor octal | Valor binario | Valor decimal | Representación ASCII |
|-------------|------------------|-------------|---------------|---------------|----------------------|
|     hlt     |       0x08       |      10     |    00001000   |       8       |          `BS`        |
|     nop     |       0x11       |      21     |    00010001   |      17       |         `DC1`        |
|     mov     |       0x05       |       5     |    00000101   |      18       |         `DC2`        |
|     lor     |       0x10       |      20     |    00010100   |      20       |         `DC4`        |
|     add     |       0x0e       |      16     |    00001110   |      14       |          `SO`        |
|     sub     |       0x0f       |      17     |    00001111   |      15       |          `SI`        |
|     inc     |       0x0c       |      14     |    00001100   |      12       |          `FF`        |
|     dec     |       0x0d       |      15     |    00001101   |      13       |          `CR`        |

## Véase también
1. [Registros](https://github.com/Mivip-org/mivip/wiki/Registros)
2. [Conjunto de instrucciones](https://github.com/Mivip-org/mivip/wiki/Conjunto-de-instricciones)
