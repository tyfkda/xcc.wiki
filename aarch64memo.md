aarch64 memo
============

## Registers

  * `X0`~`X30`
  * `X31` = `SP` or `ZR`(Zero register)
  * `X30` = Procedure link register (Return address)
  * `X29` = Frame Pointer


## Calling conventions

[Calling convention # ARM(A64) - Wikipedia](https://en.wikipedia.org/wiki/Calling_convention#ARM_(A64))

  | Regs. | Purpose |
  |----|----|
  | `X0`~`X7` | Function parameters |
  | `X9`~`X15` | Local variables:  (Caller save) |
  | `X19`~`X29` | Callee save |
  | `X29` | Frame pointer (`FP`) |
  | `X30` | Procedure link register (`LR`) |
  | `X31` | Stack pointer (`SP`) |

//
