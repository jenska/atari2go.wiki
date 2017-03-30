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


### type EA interface

### type Operand
