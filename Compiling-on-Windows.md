## Contents

1. [Building Gosu](#building-gosu)
2. [Building MRuby](#building-mruby)
3. [Building The Wrapper](#building-the-wrapper)
4. [Distributing](#distributing)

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

## Building MRuby

### Requirements

You'll need [MSYS2](https://www.msys2.org/) to complete this step. With the following packages:

```console
ruby
git
make
cmake
mingw-w64-ucrt-x86_64-gcc
mingw-w64-ucrt-x86_64-dlfcn
```

Install them with the following command:

```console
pacman -S ruby git make cmake mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-dlfcn
```

### Building

Get the source code from the [tags page](https://github.com/mruby/mruby/tags), extract it on the **same directory** where the `gosu` folder from the previous step is, in a way that the directory structure will be like this:

```console
.
├── gosu
|   ├── ffi
|   |   └── headers needed for compilation
│   └── lib64
│       ├── gosu.lib
│       └── gosu-ffi.lib
└── mruby
```

You can use the following MRuby configuration:

```ruby
MRuby::Build.new do |conf|
  conf.toolchain :gcc

  conf.gembox 'default'

  conf.gem github: 'chadowo/mruby-gosu'
  conf.gem github: 'mattn/mruby-require' # Add require and load functionality to MRuby

  conf.cc.defines << 'MRB_INT64'
  conf.cc.flags << '-fpermissive' # Needed for mruby-require

  linker.libraries.push('ws2_32')

  conf.enable_debug
  conf.enable_cxx_abi
end
```

Save it as `gosu.rb` in the MRuby `build_config` directory, then we use the `MRUBY_COFIG` environment variable to select our configuration.

In a MSYS2 console, use the following command to build MRuby:

```console
MRUBY_CONFIG=gosu rake
```

Remember to run it on the root MRuby directory. As the compilation finalizes, you'll get the `libmruby.a` file, in the `build/host/lib/` directory.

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