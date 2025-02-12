### OS, environment related

  * [Red Zone](https://en.wikipedia.org/wiki/Red_zone_(computing)) : 128 bytes safe stack area in leaf function


### Tools

#### Csmith

[csmith-project/csmith: Csmith, a random generator of C programs](https://github.com/csmith-project/csmith)

  * Generate random C program. It can use to detect compiler bugs.

```sh
# Mac
export CSMITH_PATH=$HOMEBREW_CELLAR/csmith/2.3.0/include/csmith-2.3.0
```

  * `csmith > tmp.c`
  * `cc -I $CSMITH_PATH tmp.c`

//