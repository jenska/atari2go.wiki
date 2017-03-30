M68K uses 16bits (a Word) to encode the instruction set. The majority of this 16bit opcodes use the lowest 6bits to encode the addressing mode. The following addressing modes are support by M68K cpu

    | *Addressing Mode*                 | *Format*   | *M*   |  *Xn* |
    | Data Register                     | Dn         | 0 0 0 |  reg  |
    | Address Register                  | An         | 0 0 1 |  reg  |
    | Indirect Address                  | (An)       | 0 1 0 |  reg  |
    | Address with Postincrement        | (An)+      | 0 1 1 |  reg  |
    | Address with Predecrement         | -(An)      | 1 0 0 |  reg  |
    | Address with Displacement         | d16(An)    | 1 0 1 |  reg  |
    | Address with Index                | d8(An,Xn)  | 1 1 0 |  reg  |
    | Absolute Short                    | xxxx.W     | 1 1 1 | 0 0 0 |
    | Absolute Long                     | xxxxxxxx.L | 1 1 1 | 0 0 1 |
    | Program Counter with Displacement | d16(PC)    | 1 1 1 | 0 1 0 |
    | Program Counter with Index        | d8(An,Xn)  | 1 1 1 | 0 1 1 |
    | Immediate                         | #immediate | 1 1 1 | 1 0 0 |

## ea.go
### type EA interface
all addressing modes implement the EA interface 
### type Operand struct
global instances of Operand <code>Byte, Word, Long</code> describe the attributes of the M68K data types (size, alignement, bitmasks...) and are used to parameterize the EA for accessing memory/registers. 
This avoids to implement triplets of read and write operations for memory/register access for the EA modes.
### var ea[2^6]EA
array contains predefined and pre-instanciated EA implementations for the addressing modes listed in the above table