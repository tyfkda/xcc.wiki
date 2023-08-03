### Specification

  * [N1570 April 12, 2011 ISO/IEC 9899:201x](http://port70.net/~nsz/c/c11/n1570.html)


### Mnemonic

  * `mov dst, src` : dst <- src
  * `ldr dst, src` : dst <- src
  * `str src, dst` : src -> dst
  * `add dst, opr1, opr2` : dst <- opr1 + opr2


### Misc

  * [Compiler Explorer](https://godbolt.org/)
  * [opv86](https://hikalium.github.io/opv86/)
  * [命令エンコード - panda's tech note](https://ja.tech.jar.jp/x86/encode.html) ModR/M など解説あり
  * [第 7 章 オブジェクトファイル形式 (リンカーとライブラリ)](https://docs.oracle.com/cd/E19683-01/817-4912/6mkdg542u/index.html)

### Optimization
#### SSA

  * [SSA Bibliography](http://www.dcs.gla.ac.uk/~jsinger/ssa.html)
  * [Static Single Assignment Book [pdf] \| Hacker News](https://news.ycombinator.com/item?id=9376184)
  * [静的単一代入形式を用いた最適化(導入編)](https://www.jstage.jst.go.jp/article/jssst/25/1/25_1_1_19/_article/-char/ja/)、[(発展編)](https://www.jstage.jst.go.jp/article/jssst/25/1/25_1_1_30/_article/-char/ja/)
  * [静的単一代入形式からの逆変換アルゴリズムの比較と評価](https://ci.nii.ac.jp/naid/110002769909), pdf
  * [mem2regを解説してみる - Qiita](https://qiita.com/uint256_t/items/4bc1c1437470c950bd3f)

#### Register allocation

  * [Linear Scan Register Allocation](https://www2.seas.gwu.edu/~hchoi/teaching/cs160d/linearscan.pdf), MASSIMILIANO POLETTO and VIVEK SARKAR



### ABI

#### Variable Argument Lists

  * System V ABI  AMD64 Specification 3.5.7 Variable Argument Lists

  * %raxにxmmの個数を入れて渡す

  * Offset:
    * %rdi 0
    * %rsi 8
    * %rdx 16
    * %rcx 24
    * %r8 32
    * %r9 40
    * %xmm0 48
    * %xmm1 64
    * . . .
    * %xmm15 288

```c
typedef struct {
  unsigned int gp_offset;                                                                           
  unsigned int fp_offset;                                                                           
  void *overflow_arg_area;                                                                          
  void *reg_save_area;                                                                              
} va_list[1];                                                                                       
```

```asm
  movl l->gp_offset, %eax
  cmpl $48, %eax  ;; Is register available?
  jae stack  ;; If not, use stack
  leal $8(%rax), %edx  ;; Next available register
  addq l->reg_save_area, %rax  ;; Address of saved register
  movl %edx, l->gp_offset  ;; Update gp_offset
  jmp fetch
stack: movq l->overflow_arg_area, %rax  ;; Address of stack slot
  leaq 8(%rax), %rdx  ;; Next available stack slot
  movq %rdx,l->overflow_arg_area  ;; Update
fetch: movl (%rax), %eax  ;; Load argument
```

### Environment

#### For macOS

  * [macOS で動かす C コンパイラを C で作った - kawasin73のブログ](https://kawasin73.hatenablog.com/entry/2019/01/05/183917)


### Library functions, algorithm

#### float => string

  * [ulfjack/ryu: Converts floating point numbers to decimal strings](https://github.com/ulfjack/ryu)
  * [浮動小数点数の文字列化（基数変換） \| 雑記帳](https://blog.miz-ar.info/2022/04/float-to-string/#more-5336)

//
