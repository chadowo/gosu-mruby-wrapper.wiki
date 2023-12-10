## Contents

1. [Why](#the-why)  
    1. [Gems](#gems)
    2. [Reduced Feature Set](#reduced-feature-set)

## Why

As you may know, this project uses [MRuby](https://mruby.org/) to run Ruby code, as so, it is subject to the inherent [limitations of MRuby](https://github.com/mruby/mruby/blob/master/doc/limitations.md). Of course this doesn't mean your game needs to be rebuilt from the ground up, but it'll (probably) need some changes to work correctly.

### Gems

You can't use *most* CRuby gems on MRuby, and gems that use C-extensions are impossible to use. however gems that are made in *pure ruby* using a more or less reduced feature set could probably work, of course you'd have to bundle the gem's code with your own to use it, similar to how most libraries are used in [Love2D](https://love2d.org/).

### Reduced Feature Set

Not every gem of the Ruby standard library has a MRuby counterpart available, and not all features might be available. I recommend taking a look on the [MRuby mrbgems](https://github.com/mruby/mruby/tree/master/mrbgems) to see what's available by the MRuby developers, and the [gembox](https://github.com/Chadowo/gosu-mruby-wrapper/blob/main/scripts/mruby/gosu.gembox) used in this repository to see what it's bundled.