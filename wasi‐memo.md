### How to run wcc-gen2

Our:

```sh
$ make wcc-gen2
$ ./tool/run-gen2wcc.sh examples/hello.c
$ ./tool/runwasi a.wasm
```

Wasmer:

```sh
$ wasmer --dir=. --mapdir=/tmp:/tmp cc.wasm -- examples/hello.c
cannot open temporary file
```

他に、

  * `getcwd` を使ってるけど、emccだとその関数は使えないっぽい？

//