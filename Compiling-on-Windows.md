## Contents

1. [Building Gosu](#building-gosu)
2. [Building The Wrapper](#building-the-wrapper)
3. [Distributing](#distributing)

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

Get the source code from [releases page](https://github.com/Chadowo/gosu-mruby-wrapper/releases/tag/v0.0.1) and extract it, on the `vendor` directory, under `mruby/` put `libmruby.a`, and create another directory there named `gosu`, as you guessed, the `.lib` files we built earlier will go there. then proceed to create the `build` directory in the source code directory.

On a MSYS2 console under `build/`:

```console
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