riscv64 memo
============

### Registers

  | Regs.       | Alias      | Purpose |
  |-------------|------------|---------------------|
  | `x0`        | `zero`     | Function parameters |
  | `x1`        | `ra`       | Return Address |
  | `x2`        | `sp`       | Stack Pointer |
  | `x3`        | `gp`       | Global Pointer |
  | `x4`        | `tp`       | Thread Pointer |
  | `x5`        | `t0`       | Work, Link Register |
  | `x6`~`x7`   | `t1`~`t2`  | Work Register |
  | `x8`        | `s0/fp`    | Permanent, Frame Pointer |
  | `x9`        | `s1`       | Permanent Register |
  | `x10`~`x17` | `a0`~`a7`  | Function Parameter Register |
  | `x18`~`x27` | `s2`~`s11` | Permanent Register |
  | `x28`~`x31` | `t3`~`t6` | Work Register |


### Instructions

  * `li`: load immediate (~6bit)
  * `ret`

#### Conditional Jump

  * `Bxx`

  | Opcode      | Condition |
  |-------------|-----------|
  | `beq`       | `==`      |
  | `bne`       | `!=`      |
  | `blt`       | `<`       |
  | `bge`       | `>=`      |
  | `bltu`      | `<` (unsigned) |
  | `bgeu`      | `>=` (unsigned) |


### Calling Convention

  * Chapter 18. Calling Convention: <https://riscv.org/wp-content/uploads/2015/01/riscv-calling.pdf>


### Misc

  * RISC-V Sign Extension
Optimizations: <https://llvm.org/devmtg/2022-11/slides/TechTalk21-RISC-VSignExtensionOptimizations.pdf>

//
