## Contents

1. [Requirements](#requirements)
2. [Building Gosu](#building-gosu)
3. [Building The Wrapper](#building-the-wrapper)
4. [Distributing](#distributing)

## Requirements

We'll use [MSYS2](https://www.msys2.org/) for most steps except when building Gosu. In MSYS2, install the following packages:
```console
ruby
git
make
cmake
mingw-w64-ucrt-x86_64-gcc
mingw-w64-ucrt-x86_64-dlfcn
mingw-w64-ucrt-x86_64-binutils # Optional, if you want to strip the binary
```

## Building Gosu

Get the source code from the [releases page](https://github.com/gosu/gosu/releases) then extract it on some place, make sure the directory is named `gosu` after the extraction. Then build the Visual C++ project under `windows/Gosu.sln`, you can use either `msbuild` or `vcexpress` from the command line to build it:

```console
msbuild Gosu.sln /p:Configuration=Release
```
or
```console
vcexpress Gosu.sln /p:Configuration=Release
```

Once the compilation is done you'll get two files that we'll need later, `Gosu.lib` and `gosu-ffi.lib`. Those files need to be in the `lib64` directory so MRuby can build correctly, the `Gosu.lib` file should be there already, then you'll only need to move the `gosu-ffi.lib` that is in the `windows/x64/Release/` directory. Rename `Gosu.lib` to `gosu.lib` too.

## Building The Wrapper

Get the source code from [releases page](https://github.com/Chadowo/gosu-mruby-wrapper/releases) and extract it, on the `vendor` directory,  create another directory named `gosu`, as you guessed, the `.lib` files we built earlier will go there. Then proceed to build the project as usual.

On a MSYS2 console:

```console
mkdir build
cd build
cmake ..
make
```

And that's it!

## Distributing

You'll need some `.dll`s for it work correctly, here's the list:
- `gosu-ffi.dll`: built when we built Gosu, on the `lib64/` directory.
- `SDL2.dll`: on the `lib64/` directory. 
- `libstdc++-6.dll`: on `msy64/ucrt64/`.
- `libgcc_s_seh-1.dll`: on `msy64/ucrt64/`.
- `libwinpthread-1.dll`: on `msy64/ucrt64/`.