## Contents

1. [Get The Binary](#get-the-binary)
2. [Executing A Game](#executing-a-game)

## Get The Binary

You can get a build from the [releases page](https://github.com/Chadowo/gosu-mruby-wrapper/releases) or if you want the latest changes, from the [Actions page](https://github.com/Chadowo/gosu-mruby-wrapper/actions) on this repo.

## Executing A Game

### Command Line

Call the binary with your game's entry point (generally `main.rb`) as argument:

```console
GosuMRuby main.rb
```

In the same way, you can run [mrb](https://mruby.org/docs/articles/executing-ruby-code-with-mruby.html#bytecode-mrb) files too.

### Entrypoint File

**NOTE**: experimental, feel free to [raise an issue](https://github.com/Chadowo/gosu-mruby-wrapper/issues/new) if you have a suggestion.

If there's a file named `entrypoint.rb` in the same directory as the executable, it'll load that automatically, as the name suggests it's your entry point, `require` your game file and setup everything necessary to run your game. The main idea for this way of loading your game is that it'll work like any other game out there, just double-click it and play, unlike the command line approach, where you need to run a command, this one is the most similar experience to a portable game.