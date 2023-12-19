## Contents

1. [Get The Binary](#get-the-binary)
2. [Executing A Game](#executing-a-game)   
   1. [Command Line](#command-line)
   2. [Boot File](#boot-file)
   3. [Embedding](#embedding)
3. [Packaging](#packaging)
   1. [Simple](#simple)
   2. [Going Further](#going-further)
   3. [Windows Icon](#windows-icon)

## Get The Binary

You can get a build from the [releases page](https://github.com/Chadowo/gosu-mruby-wrapper/releases) or if you want the latest changes, from the [Actions page](https://github.com/Chadowo/gosu-mruby-wrapper/actions) on this repo.

## Executing A Game

The next entries will explain the different ways to run your game with this utility, if you want to know
the pros and cons of each take a lok at the following table:

|              | Standalone | Ruby Code is Hided |
|--------------|------------|--------------------|
| Command Line | ~¹         | ✘²                 |
| Boot File    | ✔          | ✘³                 |
| Embedding    | ✔          | ✔                  |

- **¹**: while the program is fully standalone, the user has to open a terminal to run your game. This can be a deal-breaker
if your players expect the classic click'n'run functionality of games. In case you intend to launch your game this way, you'll need
to make custom launchers for each platform (an `.ink` or `.bat` in Windows, `.desktop` or `.sh` on Linux, for example)
- **²** **³**: a possible workaround is [compiling your Ruby source code to bytecode](https://mruby.org/docs/articles/executing-ruby-code-with-mruby.html#bytecode-mrb) with `mrbc`. It is to note that as of 
now there aren't any known methods to reverse-engineer the bytecode.

### Command Line

Call the binary with your game's entry point (generally `main.rb`) as argument:

```console
gosu-mruby main.rb
```

It can run both Ruby and bytecode files.

### Boot File

**NOTE**: experimental, feel free to [raise an issue](https://github.com/Chadowo/gosu-mruby-wrapper/issues/new) if you have a suggestion.

If there's a file named `boot.rb` in the same directory as the executable, it'll load that automatically, this way your users don't have to launch a terminal to run your game, just a click is needed and nothing more.

Normally, your `boot.rb` file will have something like this:
```ruby
$: << 'src' # Add the src directory to the load path

require 'main'

# If you start your game loop in main or whatever other file, this isn't needed, however
# it can be done too here too
# MyGameWindow.new.show
```

### Embedding

Also can be called *Fused mode*, this way is more complex than the other two, but admittedly the one with the more pros.
Take a look at its [wiki page](https://github.com/Chadowo/gosu-mruby-wrapper/wiki/Fused-Mode).

## Packaging

### Simple

Once you have setup your project to be executed, you can package it as it is! There's no special thing to, just ZIP your
game along with the shared libraries (`.dll`s, `.so`s) and distribute it, make sure to rename the generic name of the executable 
to one of your liking too.

### Going Further

You could try to use one of the platform-specific ways of packaging:

- Windows
    1. MSI: [InnoSetup](https://jrsoftware.org/isinfo.php), [NSIS](https://nsis.sourceforge.io/Main_Page), [Squirrel](https://github.com/Squirrel/Squirrel.Windows) or other installers.
- Linux
    1. `.deb`, `.rpm`: I don't really know the specifics of how to make one of this.
    2. AppImage: [official packaging manual](https://docs.appimage.org/packaging-guide/index.html).
    3. Flatpak: [official getting started manual](https://docs.flatpak.org/en/latest/getting-started.html).

**WARNING**: not tested, it'll be appreciated if you could contribute a guide if you do manage to package to 
one of this formats!

### Windows Icon

The icon of the executable can be changed using [Resource Hacker](https://www.angusj.com/resourcehacker/#download). The steps are the following:

1. Open the executable, and you'll be greeted by this empty screen:
    ![empty_screen](https://github.com/Chadowo/gosu-mruby-wrapper/assets/83732118/fe3c9969-f0e9-425d-8759-3a4fdc30baa4)
2. In the **Action** menu, select "Add an Image or Other Binary Resource":
    ![add_binary_resource](https://github.com/Chadowo/gosu-mruby-wrapper/assets/83732118/9c561fff-3a52-4244-aaad-d036d8ad2a16)
3. Then in the following screen, click **Select File...** and select your `.ico`:  
    ![select_file](https://github.com/Chadowo/gosu-mruby-wrapper/assets/83732118/1c28435a-4ac0-4fd6-b657-83960bce256b)
4. Once you select the icon, the resource type will be `ICONGROUP` automatically, click **Add Resource...**:  
    ![add_resource](https://github.com/Chadowo/gosu-mruby-wrapper/assets/83732118/56962ec9-2af3-49ce-8e5a-0b3fbbe5a023)
5. And finally, save:  
    ![save](https://github.com/Chadowo/gosu-mruby-wrapper/assets/83732118/65f19444-c247-4edc-99da-4be87ac297e9)