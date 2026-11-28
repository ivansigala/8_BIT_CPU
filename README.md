# 8-bit CPU in Verilog

An 8-bit accumulator CPU written from scratch in Verilog for a digital systems course, running on a Digilent Basys 3
(Artix-7) board. It executes a program stored in ROM and shows the accumulator and the program counter on the board's
four 7-segment digits.

## Architecture

| Block | File | What it does |
|---|---|---|
| Program counter | `imports/PC.v` | 8-bit; next instruction, jump to `K`, or skip one instruction |
| ROM | `imports/ROM.v` | 12-bit program memory, addresses 1–255 |
| Control unit | `imports/CONTROL_UNIT.v` | decodes the 4-bit opcode into the select and write-enable signals |
| ALU | `imports/ALU.v` | add, subtract, OR, AND, XOR, NOT, pass-through; carry output |
| Accumulator | `imports/W_REGISTER.v` | 8-bit working register, the ALU's first operand |
| RAM | `imports/RAM.v` | 256 × 8-bit data memory |
| Operand mux | `imports/MUX_8_BIT..v` | picks the ALU's second operand: the constant `K` or `RAM[K]` |
| Clock prescaler | `imports/prescaler.v` | divides the board's 100 MHz clock down to about one instruction every 2 s |
| Display driver | `four_displays_driver/` | multiplexes the four 7-segment digits (hex) |

`CPU.v` is the top module and wires the blocks together. The zero flag `Z` is registered there: it is set when the
ALU result of the previous instruction was 0.

## Instruction format

Every instruction is 12 bits: a 4-bit opcode followed by an 8-bit operand `K`. Depending on the opcode, `K` is a
constant, a RAM address or a ROM address.

```
 11        8 7                0
+-----------+------------------+
|  opcode   |        K         |
+-----------+------------------+
```

| Opcode | Operation |
|---|---|
| `0` | `Acc = RAM[K]` |
| `1` | `Acc = Acc + K` |
| `2` | `Acc = Acc - K` |
| `3` | `Acc = Acc + RAM[K]` |
| `4` | `Acc = Acc - RAM[K]` |
| `5` | `RAM[K] = Acc` |
| `6` | jump to ROM address `K` |
| `7` | skip the next instruction if `Z` is set |
| `8` | `Acc = Acc \| K` |
| `9` | `Acc = Acc & K` |
| `A` | `Acc = Acc ^ K` |
| `B` | `Acc = ~RAM[K]` |
| `C` | `Acc = Acc \| RAM[K]` |
| `D` | `Acc = Acc & RAM[K]` |
| `E` | `Acc = Acc ^ RAM[K]` |
| `F` | `Acc = K` |

## Writing a program

The program is the `case` table in `imports/ROM.v`: one 12-bit word per address, written in hex as opcode then `K`.
For example `12'hF05` loads the constant 5 into the accumulator and `12'h501` stores the accumulator in `RAM[1]`.
Reset puts the program counter at 0, which holds no instruction, so the program starts at address 1. The ROM in
the repository holds a short demo loop.

## Running it on the Basys 3

1. Create a Vivado project for the Basys 3 (XC7A35T-1CPG236C).
2. Add `CPU.v`, everything in `imports/` and `four_displays_driver/` as design sources, and `CPU.xdc` as the
   constraints file.
3. Generate the bitstream and program the board.

| Board resource | Signal |
|---|---|
| 100 MHz clock (W5) | `clk` |
| Centre button (U18) | `reset` |
| LED 0 (U16) | `Carry` |
| 7-segment display | accumulator and program counter, in hex |

To run faster or slower, change `scale_factor` of the prescaler instance in `CPU.v`.

## Author

Diego Iván Sigala Sánchez
