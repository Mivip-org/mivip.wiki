![](https://user-images.githubusercontent.com/31870298/48855997-09ca5d80-ed94-11e8-9e06-00e17afa2b85.png)    
The mivip instruction set is very reduced. It only has height instructions, although it is believed that it will expand at some point. For this reason, the microcontrollers and processors of the family are considered MISC (Minimal Instruction Set Computers).

## Instructions length
The instructions are not of a fixed width, their size can vary from 8 to 24 bits.

## List of instructions
### General instructions
+ `hlt`: It tells the processor to stop the execution.
+ `nop`: It has no effect. Useful for debugging.

### Memory instructions
+ `mov`: Moves to the register indicated as the first parameter the hexadecimal value indicated in the second argument.
+ `lor`: Load the hexadecimal value indicated in the second parameter to the register indicated in the second argument.

### Instrucciones aritmeticas
+ `add`: Add the value of the register indicated as the first parameter plus the hexadecimal value indicated in the second parameter and store the result in that register.
+ `sub`: Subtracts the value of the register indicated as the first parameter minus the hexadecimal value indicated in the second parameter and stores the result in that register.

### Counting instructions
+ `inc`: Increase the value of the register indicated as the first argument.
+ `dec`: Decrease the value of the register indicated as the first argument.

## See also
1. [Registers](https://github.com/Mivip-org/mivip/wiki/en:Registers)
2. [Video memory](https://github.com/Mivip-org/mivip/wiki/en:Memory#Video-memory)