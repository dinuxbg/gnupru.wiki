### Carry flag

NOTE: Beware that the carry-flag is [incorrectly documented in TI's documentation](https://e2e.ti.com/support/processors-group/processors/f/processors-forum/1244359/sk-am64b-am64x-pru-assembler-how-works-this-bloody-carry). The description below is based on testing of the actual hardware.

The PRU core has a carry-flag, invisible to the debug register interface and reset to zero when the core is reset. The carry-flag only appears to be updated by the six add/subtract instructions (ADD, ADC, SUB, SUC, RSB, RSC).

When all operands are 32-bit, these instructions work exactly like their counterparts in the ARM and PowerPC architectures. In particular, subtract-with-carry is equivalent to add-with-carry with the complement of the second input (thus, the carry-flag acts as the inverse of a borrow-flag):
```
        add     d, a, b   ; a + b + 0
        sub     d, a, b   ; a + ~b + 1
        rsb     d, a, b   ; ~a + b + 1
        adc     d, a, b   ; a + b + carry
        suc     d, a, b   ; a + ~b + carry
        rsc     d, a, b   ; ~a + b + carry
```
This generalizes in a straightforward way to the case when all operands are 16-bit or all operands are 8-bit, e.g.:
```
        sub/suc r2, r0, r1
```
is equivalent to:
```
        sub/suc r2.b0, r0.b0, r1.b0
        suc     r2.w1, r0.w1, r1.w1
        suc     r2.b3, r0.b3, r1.b3
```
If source operands are narrower than the destination then they are simply zero-extended to the width of the destination operand (before taking the complement for subtract). There are a few ways to describe the operation of PRU's add/subtract for arbitrary operand widths. In what follows, let N be the width of the destination operand in bits (8, 16, or 32).

One description is that they behave like N-bit add/subtract-with-carry, but bit N of any source operand that's wider than N bits is XORed into the carry-out. A more elegant description of add-with-carry is:
```
temp = a + b + carry_in   // sum computed with at least N+1 bits, all terms zero-extended
d = bits 0..N-1 of temp
carry_out = bit N of temp
```

Subtract-with-carry can be described as add-with-carry with the N least significant bits of the second source operand complemented, but a nicer description is:
```
borrow_in = ! carry_in
temp = a - b - borrow_in   // sum computed with at least N+1 bits, all terms zero-extended
d = bits 0..N-1 of temp
borrow_out = bit N of temp
carry_out = ! borrow_out
```

### Simulation

```cpp
void pru_add( auto *d, u32 a, u32 b, bool *carry_out, bool carry_in = false ) {
	u64 sum = (u64)a + b + carry_in;
	*d = sum;
	*carry_out = sum >> (sizeof(*d) * 8) & 1;
}

void pru_sub( auto *d, u32 a, u32 b, bool *carry_out, bool carry_in = true ) {
	u64 sum = (u64)a - b - ! carry_in;
	*d = sum;
	*carry_out = !( sum >> (sizeof(*d) * 8) & 1 );
}
```

### Useful sequences

Loading a value into the carry flag:
```
        add     r0, r0, 0       ; carry = false
        sub     r0, r0, 0       ; carry = true
        sub     tmp, a, b       ; carry = (a >= b)
        rsb     tmp, a, b       ; carry = (a <= b)
        sub     tmp, a, 1       ; carry = (a != 0)
        rsb     tmp, a, 0       ; carry = (a == 0)
        add     a.b0, a, 0      ; carry = (a >>  8 & 1)
        add     a.w0, a, 0      ; carry = (a >> 16 & 1)
        sub     tmp8, a.b0, 128 ; carry = (a >>  7 & 1)
        sub     tmp8, a.b1, 128 ; carry = (a >> 15 & 1)
        sub     tmp8, a.b2, 128 ; carry = (a >> 23 & 1)
        sub     tmp8, a.b3, 128 ; carry = (a >> 31 & 1)
        sub     a.b0, a, 0      ; carry = !(a >>  8 & 1)
        sub     a.w0, a, 0      ; carry = !(a >> 16 & 1)
        rsb     tmp8, a.b0, 127 ; carry = !(a >>  7 & 1)
        rsb     tmp8, a.b1, 127 ; carry = !(a >> 15 & 1)
        rsb     tmp8, a.b2, 127 ; carry = !(a >> 23 & 1)
        rsb     tmp8, a.b3, 127 ; carry = !(a >> 31 & 1)
```
(`tmp` is a temporary that's at least as wide as the source operands, `tmp8` is an 8-bit temporary)

Save/restore is most conveniently done using
```
        suc     save_reg,  r0, r0       ; save_reg = carry - 1,  carry preserved
        ...
        rsb     tmp,  save_reg, 0       ; carry = (save_reg == 0)
```
