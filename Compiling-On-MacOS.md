## Contents

1. [Requirements](#requirements)
2. [Building Gosu](#building-gosu)
3. [Building The Wrapper](#building-the-wrapper)
4. [Distributing](#distributing)

### Requirements

For Gosu, check [this](https://github.com/gosu/gosu/wiki/Getting-Started-on-OS-X#prerequisites) out. You'll also need a working installation of Ruby, Git and CMake.

## Building Gosu

Get the source code from the [releases page](https://github.com/gosu/gosu/releases) then extract it on some place. And run the 
following commands there:

```console
mkdir build
cd build
cmake ..
make
```

Note the generated `libgosu.dylib` and `ffi/libgosu-ffi.dylib`, we'll need them later.

## Building The Wrapper

Get the source code from the [releases page](https://github.com/Chadowo/gosu-mruby-wrapper/releases/) and extract it, on the `vendor` directory, create a directory named `gosu`, then move the `ffi` directory of Gosu there, and make another directory named `lib64`, 
place the `.dylib` files there. Your final directory structure should look like this:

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
    │       ├── libgosu-ffi.dylib
    │       └── libgosu.dylib
    ├── mruby
    ├── physfs
    └── whereami
```

Then proceed to build the project as usual.

```console
mkdir build
cd build
cmake ..
make
```

And that's it!

## Distributing

Since we can't expect every person to ever run the compiled binary to have Gosu installed on their system, we'll need to bundle the `.dylib` files with the binary, using `install_name_tool` we can tell the executable to look for the dynamic libraries in its directory.

```console
install_name_tool -add_rpath @executable_path/. gosu-mruby
```

Then, just bundle the `.dylib`s and you're done.
