### OS, environment related

  * [Red Zone](https://en.wikipedia.org/wiki/Red_zone_(computing)) : 128 bytes safe stack area in leaf function


### Tools

#### CSmith

  * [csmith-project/csmith: Csmith, a random generator of C programs](https://github.com/csmith-project/csmith)

```sh
# Mac
export CSMITH_PATH=$HOMEBREW_CELLAR/csmith/2.3.0/include/csmith-2.3.0
```

  * `cc -I $CSMITH_PATH foo.c`

//