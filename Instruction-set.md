## First Approach

M68000 CPU opcodes are 16bit values (plus 0-8 bytes depending on the effective address mode). 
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
			addInstruction(cpu, 0x7000 + (reg << 9) + imm, func() int { return moveq(cpu, register, data) })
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
Currently I do not have an idea, how to improve this without changing the programming model. Perhaps a later Go release will fix this. So I am not sure how to continue on this issue. Perhaps I will have a closer look on Rust until I wait for Go 1.9
