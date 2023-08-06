aarch64 memo
============

  * Reference: [Arm Architecture Reference Manual for A-profile architecture](https://developer.arm.com/documentation/ddi0487/ha/)
  * [Releases · ARM-software/abi-aa](https://github.com/ARM-software/abi-aa/releases)
    * [abi-aa/aapcs64.rst at main · ARM-software/abi-aa](https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst)
  * [Writing ARM64 Code for Apple Platforms \| Apple Developer Documentation](https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms) Mac向け

  * [Arm64(ARMv8) Assembly Programming (00)](https://www.mztn.org/dragon/arm6400idx.html#toc)


### Mnemonic

  * `mov dst, src` : dst <- src
  * `ldr dst, src` : dst <- src
  * `str src, dst` : src -> dst
  * `add dst, opr1, opr2` : dst <- opr1 + opr2


## Registers

  * `X0`~`X30`
  * `X31` = `SP` or `XZR`(Zero register)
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

### 構造体引数

  * 構造体が格納されているアドレスをレジスタで渡してるっぽい

### 構造体戻り値

  * `x8`に格納先アドレスを渡してるっぽい


### Appple M1

Variaic function parameters: 常にスタック経由で渡される。

> [Addressing Architectural Differences in Your macOS Code \| Apple Developer Documentation](https://developer.apple.com/documentation/apple-silicon/addressing-architectural-differences-in-your-macos-code)
> 
> **Don’t Redeclare a Function to Have Variable Parameters**
> 
> ...
> On arm64, the compiler always places variadic parameters on the stack, regardless of whether registers are available.

//
