## First Approach

M68000 CPU opcodes are 16bit values (folowed by 0-8 bytes depending on the effective address mode). 

First idea was to create an array of length 2^16 and map a pre-defined "first class go function" to each opcode. 
Instructions implement the simple function
<code>type Instruction func() int</code>
This results in a setup like in the following example:
<pre>
func registerMove(cpu *M68k) {
	// moveq 0x0700
	for reg := 0; reg < 8; reg++ {
		for imm := 0; imm < 256; imm++ {
                        // declarations and assignments to local vars
			register := reg 
			data := int(int8(imm))
			addInstruction(cpu, 0x7000 + (reg << 9) + imm, 
                          func() int { return moveq(cpu, register, data) })
		}
	}
}

func moveq(cpu *M68k, reg, data int) int {
	cpu.D[reg] = uint32(data)
	cpu.SR.N, cpu.SR.Z = data < 0, data == 0
	cpu.SR.C, cpu.SR.V = false, false
	return 4
}
</pre>

However an early benchmark on a dual core Intel i7 6600U proved that this simple and elegant approach is surprisingly slow (compared to one of my earlier Java implementations). I measured ~2 emulator MIPS, which is not acceptable.

## Second Approach

My assumption was, that local vars like <code>register</code> and <code>data</code> in the example above are allocated or copied to the heap. Thats why I tried to avoid to encapsulate the instruction functions into first class functions. Instead I moved parts of the decoder into the instruction function itself. The only parameter of the instruction function type that's left is the reference to the cpu. To avoid to implement 2^16 instructions, I predefined an []Instruction array of 2^10 elements, this means that the 16-bit opcode is right-shifted by 6 and the corresponding element in the array is called. The instruction function can access the opcde by cpu.ir (instruction register) and evaluate values, addressing modes, etc. by itself. 

<pre>
type Instruction func(cpu *M68k) int

func (cpu *M68k) init68000InstructionSet() {
	cpu.instructions = []Instruction{
	...
	moveq, moveq, moveq, moveq, nil, nil, nil, nil, /* 7000 */
	moveq, moveq, moveq, moveq, nil, nil, nil, nil, /* 7200 */
	moveq, moveq, moveq, moveq, nil, nil, nil, nil, /* 7400 */
	moveq, moveq, moveq, moveq, nil, nil, nil, nil, /* 7600 */
	moveq, moveq, moveq, moveq, nil, nil, nil, nil, /* 7800 */
	moveq, moveq, moveq, moveq, nil, nil, nil, nil, /* 7A00 */
	moveq, moveq, moveq, moveq, nil, nil, nil, nil, /* 7C00 */
	moveq, moveq, moveq, moveq, nil, nil, nil, nil, /* 7E00 */
	...}
	
func moveq(cpu *M68k) int {
	opcode := cpu.ir
	reg := (opcode >> 9) & 0x7
	data := int(int8(opcode & 0xff))
	cpu.D[reg] = uint32(data)
	cpu.SR.N, cpu.SR.Z = data < 0, data == 0
	cpu.SR.C, cpu.SR.V = false, false
	return 4
}
</pre>

## Final Approach

While I tried to implement a struct type per CPU instruction that hold pre-calculated values and addresses, defined an Instruction interface to implement per instruction and stored this in an [2^16]Instruction array, I found that all the aproaches are nearly of identical performance. I did some more precise benchmarks (not using the testing.B functions) and got around 26x speed of an 68000 CPU running on 8MHz. 
I decided to switch coding back to the first approach, because it produces not too much boilerplate code. But this time with maximum pre-calculation of values and addresses. Hopefully the Go compiler will have some more optimizations in future releases beyond 1.8.

<pre>
func registerMoveInstructions(cpu *M68K) {
	
	// moveq
	for reg := 0; reg < 8; reg++ {
		for v := -128; v < 128; v++ {
			opcode := 0x7000 + (reg << 9) + int(uint8(v))
			value := v
			target := &cpu.D[reg]
			n := value < 0
			z := value == 0
			cpu.registerInstruction(opcode, func(cpu *M68K) int {
				return moveq(uint32(value), target, &cpu.SR, n, z)
			})
		}
	}
}

func moveq(value uint32, target *uint32, sr *StatusRegister, n, z bool) int {
	*target = value
	sr.N, sr.Z = n, z
	sr.C, sr.V = false, false
	return 4
}
</pre>
