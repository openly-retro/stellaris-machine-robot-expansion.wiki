There are so many blocks of repeated code, if there was just a way to automatically generate them to avoid hours of copy-pasting and accidentally creating typos in the meanwhile....

So... "Why Not?"

The concept will be to iterate over a YAML file with info about traits, and generate GUI code and button effects for all classes, all traits, for both core-modifying and leader-making features. Then copy-paste the output into the mod's files.

[YAML files with trait info](https://github.com/openly-retro/stellaris-machine-robot-expansion/commit/bc2e39b16649785fcdcb50ed995d5a68897d9725#diff-acde686a5b2a325b958fa3f81a9d622722b102b11c836cbea6d5d06253b94295)

And [Code generation tool underway](https://github.com/openly-retro/stellaris-machine-robot-expansion/blob/a1fc6ddd8498c84852ac35cb4358e8d9c006d8b0/mre_code_tools/generate_traits_gui_and_effects.py)

Interestingly while developing this I discovered that not all the effects buttons have been renamed yet from their 3.9 versions :)

Some effects were set not to show the trait if paragons dlc isnt intalled. I felt that was redundant.. since there is code to stop it from being clicked if the dlc isn't enabled.