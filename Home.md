### PRU ELF file format
Below are some notes on the currently implemented PRU ELF file format in binutils. Comments and suggestions to make it compatible with TI's toolchain are welcome.

The current example uses the old UIO pru loader. Binutils PRU ELF firmware files have **not** been tested yet with [remoteproc](http://processors.wiki.ti.com/index.php/PRU-ICSS_Remoteproc_Driver).

PRU ELF machine code was arbitrarily chosen to be EM_PRU=0xfebc, whereas TI toolchain uses 0x90. This is due to historical reasons because gnupru was started before TI C was anounced. Once ELF relocations are synchronized, gnupru will switch to 0x90.

DATA segment is at offset 0x0. TEXT segment is put by linker at offset 0x20000000. The PMEM byte address can be calculated by masking bits 29-31 of the TEXT segment address.

## TI ELF PRU Format
Relocations:

Current Binutils/GCC equivalent   | ID | example generator for this relocation
----------------------------------|----|--------------------------------
PRU_U16      	                  | 9  | ldi r0, text_or_data_label
PRU_U16      	                  | 6  | jmp text_label
PRU_S10_PCREL	                  | e  | qbeq text_label, r1,r2
PRU_U8_PCREL                      | f  | loop text_label, r0
BFD_RELOC_32                      | b  | .uint text_or_data_label ; 4 bytes
BFD_RELOC_16	                  | 8  | .ushort text_or_data_label ; 2 bytes
????		                  | 12 | ldi32 r0, data_or_text_label

### GCC PRU ABI
The TI PRU C ABI is described in http://www.ti.com/lit/ug/spruhv7/spruhv7.pdf , table 6-3, page 101. Below are pointed only the differences between GCC PRU and TI PRU C.

Item                              | TI PRU C                     | PRU-GCC
----------------------------------|------------------------------|-----------------------------------------
Return address.                   | RA is r3.w2                  | RA is r3. This is due to current design of the pru-gcc port, and its inability to pack multiple variables into a single register.
Pointers to text segment.         | Pointer size is 16-bit.      | All pointers, including function pointers, are 32-bit.
Text labels in assembler.         |                              | Assembler programmers must mark all text labels with %pmem(__label__). Internally linker uses byte-addressing for text segment, so this explicit macro is needed to convert the byte-address to word-address.
Near/far data pointers.           | Supported.                   | Not supported.
Register packing.                 | A single 32-bit register can hold four distinct 8-bit variables. | No packing supported. One register per variable.
Function argument packing.        | Arguments "fill-in the available holes". | Arguments are placed in strictly consecutive registers, aligned to 32 bits.
Intrinsics, e.g. __xin,__xout,.   | Supported.                   | Planned to be supported, either via __builtin or inline assembly macros.
C++                               | Supported.                   | Not currently supported. Might not be that hard to implement, should anybody need it.
Endianness.                       | Both supported.              | Only little endianness supported.
PRU core versions.                | All supported.               | Only AM33xx version supported. AM437x should also work but has not been tested.
__R30/__R31 builtin variables.    | Supported.                   | Similar functionality available via inline assembler. See the blinking-led example.
Stack organization.               | **TODO**                     | **TODO**
Data variables initialization.    | Both --rom_model and --ram_model supported. | PRU GCC/Newlib CRT supports only load-time variable initialization (equivalent of TI's --ram_model)