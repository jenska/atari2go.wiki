M68K uses 16bits (a Word) to encode the instruction set. The majority of this 16bit opcodes use the lowest 6bits to encode the addressing mode. The following addressing modes are support by M68K cpu

    | *Addressing Mode*                 | *Format*   | *M*   |  *Xn* | WC  LCycles 
    | Data Register                     | Dn         | 0 0 0 |  reg  |  0  0
    | Address Register                  | An         | 0 0 1 |  reg  |  0  0
    | Indirect Address                  | (An)       | 0 1 0 |  reg  |  4  8
    | Address with Postincrement        | (An)+      | 0 1 1 |  reg  |  6 10
    | Address with Predecrement         | -(An)      | 1 0 0 |  reg  |  6 10
    | Address with Displacement         | d16(An)    | 1 0 1 |  reg  |  8 12
    | Address with Index                | d8(An,Xn)  | 1 1 0 |  reg  | 10 14
    | Absolute Short                    | xxxx.W     | 1 1 1 | 0 0 0 |  8 12
    | Absolute Long                     | xxxxxxxx.L | 1 1 1 | 0 0 1 | 12 16
    | Program Counter with Displacement | d16(PC)    | 1 1 1 | 0 1 0 |  8 12
    | Program Counter with Index        | d8(An,Xn)  | 1 1 1 | 0 1 1 | 10 14
    | Immediate                         | #immediate | 1 1 1 | 1 0 0 |  8 12

## ea.go
### type EA interface
all addressing modes implement the EA interface to <code>compute</code> the effective address.
<code>compute</code> should only be called once, since some EAs, like (Ax)+, have side effects.
### type Modifier interfaces
returned by <code>EA.compute()</code> to read/write the computed EA address. The calculated address does not change during the modifiers lifecycle.
### type Operand struct
global instances of Operand <code>Byte, Word, Long</code> describe the attributes of the M68K data types (size, alignement, bitmasks...) and are used to parameterize the EA for accessing memory/registers. 
This avoids to implement triplets of read and write operations for memory/register access for the EA modes.
### NewEAVectors -> [3*(1<<7)]EA 
factory that returns an array with predefined and pre-instanciated EA implementations for the addressing modes listed in the above table. First third contains EAs for Byte operations, second third for Word, and third for Longs.