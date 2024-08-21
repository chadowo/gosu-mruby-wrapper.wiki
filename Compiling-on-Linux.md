## Contents

1. [Requirements](#requirements)
2. [Building Gosu](#building-gosu)
3. [Building The Wrapper](#building-the-wrapper)
4. [Distributing](#distributing)

## Requirements

For Gosu, check [this](https://github.com/gosu/gosu/wiki/Getting-Started-on-Linux#dependencies) out. You'll also need
a working installation of Ruby, Git and CMake.

## Building Gosu

Get the source code from the [releases page](https://github.com/gosu/gosu/releases) then extract it on some place. And run the following commands there:

```console
cmake -S . -B build
cmake --build build
```

Note the generated `libgosu.so` and `ffi/libgosu-ffi.so`, we'll need them later.

## Building The Wrapper

Get the source code from the [releases page](https://github.com/Chadowo/gosu-mruby-wrapper/releases/) and extract it, on the `vendor` directory, create a directory there named `gosu`, then move the `ffi` directory of Gosu there, and make another directory named `lib64`, place the `.so` files there. Your final directory structure should look like this:

```console
.
├── assets
├── include
├── scripts
│   └── mruby
├── src
└── vendor
    ├── gosu
    │   ├── ffi
    │   │   └── Various headers needed for compilation...
    │   └── lib64
    │       ├── libgosu-ffi.so
    │       └── libgosu.so
    ├── mruby
    ├── physfs
    └── whereami
```

Then proceed to build the project as usual.

```console
cmake -S . -B build
cmake --build build
```

And that's it!

## Distributing

Since we can't expect every person to ever run the compiled binary to have Gosu installed on their system, we'll need to bundle the `.so` files with the binary, so just grab them from the `vendor/gosu` directory and put them with your binary. Simple as that.