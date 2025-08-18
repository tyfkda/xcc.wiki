aarch64 memo
============

  * Reference: [Arm Architecture Reference Manual for A-profile architecture](https://developer.arm.com/documentation/ddi0487/ha/)
  * [Releases · ARM-software/abi-aa](https://github.com/ARM-software/abi-aa/releases)
    * [abi-aa/aapcs64.rst at main · ARM-software/abi-aa](https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst)
  * [Writing ARM64 Code for Apple Platforms \| Apple Developer Documentation](https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms) Mac向け
  * 日本語：[Arm64(ARMv8) Assembly Programming (00)](https://www.mztn.org/dragon/arm6400idx.html#toc)


## Mnemonic

  * `mov dst, src` : dst <- src
  * `ldr dst, mem` : dst <- mem
  * `str src, mem` : src -> mem
  * `add dst, opr1, opr2` : dst <- opr1 + opr2

### Addressing

  * Indirect: `[sp, #12]`
  * Pre index: `[sp, #12]!`
  * Post index: `[sp], #12`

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
  | `X16`~`X17` | Intra-procedure-call scratch registers:  (Reserved) |
  | `X18` | _Platform Reserved_ |
  | `X19`~`X29` | Callee save |
  | `X29` | Frame pointer (`FP`) |
  | `X30` | Procedure link register (`LR`) |
  | `X31` | Stack pointer (`SP`) |


[Arm64 Assembly Language](https://nw.tsuda.ac.jp/lec/arm64/mac_m1/)
> X16, X17 はそれぞれ IP0 (1st ~~intro~~intra-procedure-call scrach register), IP1 と呼ばれていて、 リンカによって使用されることがある。 すなわち、サブルーチンコールやbranch命令の前後で値がダイナミックリンカによって値が変更される場合がある。 それ以外の場合はtemporal registerとして使っても構わない。(Arm64のbranch 命令は前後1MByteの範囲しか直接飛べない)

`X18`: Platform Reserved, do not use!
  * [Learn the architecture - A64 Instruction Set Architecture Guide](https://developer.arm.com/documentation/102374/0102/Procedure-Call-Standard)
  * [Writing ARM64 code for Apple platforms \| Apple Developer Documentation](https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms)
  * [assembly - Consequence of violating macOS's ARM64 calling convention - Stack Overflow](https://stackoverflow.com/a/71167406)


### 構造体引数

  * 構造体が格納されているアドレスをレジスタで渡してるっぽい

### 構造体戻り値

  * `x8`に格納先アドレスを渡してるっぽい


### Appple M1

#### Variaic function parameters

常にスタック経由で渡される：

> [Addressing Architectural Differences in Your macOS Code \| Apple Developer Documentation](https://developer.apple.com/documentation/apple-silicon/addressing-architectural-differences-in-your-macos-code)
> 
> **Don’t Redeclare a Function to Have Variable Parameters**
> 
> ...
> On arm64, the compiler always places variadic parameters on the stack, regardless of whether registers are available.

構造体：実体じゃなく、ポインタが積まれる？実体はまた別に置かれる？


### Linker

  * pdf: [ELF for the ARM® 64-bit Architecture (AArch64)](https://static1.squarespace.com/static/59c4375b8a02c798d1cce06f/t/59d55a7bf5e2319471bb94a4/1507154557709/ELF+for+ARM64.pdf)
  * aaelf64/aaelf64.rst: [ELF for the Arm® 64-bit Architecture (AArch64)](https://github.com/ARM-software/abi-aa/blob/main/aaelf64/aaelf64.rst)

//
