### PRU ELF file format
Below are some notes on the currently implemented PRU ELF file format in binutils. Comments and suggestions to make it compatible with TI's toolchain are welcome.

The current example uses the old UIO pru loader. Binutils PRU ELF firmware files have **not** been tested yet with [remoteproc](http://processors.wiki.ti.com/index.php/PRU-ICSS_Remoteproc_Driver).

PRU ELF machine code was arbitrarily chosen to be EM_PRU=0xfebc.

DATA segment is at offset 0x0. TEXT segment is put by linker at offset 0x20000000. The PMEM byte address can be calculated by masking bits 29-31 of the TEXT segment address.

### Assorted notes on defining a **new** GCC PRU ABI
The currently implemented register assignment in GCC PRU is not optimal for using the multiply instructions. Below is proposed a new GCC PRU ABI. Comments and suggestions to make it compatible with TI's C compiler are welcome.

Values in registers are aligned to 32bits. Consequently, function arguments are aligned to 32bits. For example, f(char a, char b) will store "a" and "b" in the lower 8bits of two separate registers r14.b0 and r15.b0.

All pointers are 32bits. Assembler programmers are expected to mark program memory labels with "%pmem()", so that assembler and linker will divide the label address by 4.

Little endianness is assumed.

Compiler is not aware and will not make use of register banks.

TODO: Try to align with TI PRU. See http://www.ti.com/lit/ug/spruhv7/spruhv7.pdf , table 6-3, page 101.
 
### Notes on register assignment
Reg#   | Usage             | Rationale and comments
-------|-------------------|----
r0     | Frame pointer     | Usually not used (-fomit-frame-pointer is default)
r1     | Stack pointer     | Any register would do as a SP due to lack of LBBO/SBBO post-inc/dec.
r2     | Return address    | JAL will store here the return address. Function epilogue will "jmp r2" back.
r3-r13 | Callee-saved      |
r14-r17| Function arguments| The first four function arguments will be stored in registers. Rest will be pushed on the stack (variable-length args are special, though).
r18-r19| Return value      | Two registers allow a function to return a 64bit value without storing it onto the stack.
r20-r24| Caller-saved      |
r25-r29| Caller-saved      | Used by MAC unit, so these should be caller-saved.
r30,r31| Special I/O       | Never used by compiler. Of course user is free to use in inline assembly.
