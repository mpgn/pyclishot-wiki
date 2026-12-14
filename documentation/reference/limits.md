---
description: What pyclishot does not draw, and what changes on Windows.
icon: triangle-exclamation
---

# Limits

## Full-screen programs

Full-screen programs (htop, vim, less, fzf) do not make a picture. Most of them give the screen back when they quit, so nothing of them is left to draw, and the others lose their background colors.

## Characters that the font lacks

* The font of `pyclishot` has no emoji, no Chinese, Japanese or Korean characters, and none of the Braille patterns that many spinners are made of. Such a character is drawn in its place with a font of your system that has it, and as an empty box when no font has it: the same output can give another picture on another machine.
* An emoji that is made of several characters (a flag, a family, a skin tone) is drawn as its parts, one after the other.

## Windows

On Windows there is no pseudo-terminal. Commands are run by `cmd.exe` with their output in a pipe, and `FORCE_COLOR` and `CLICOLOR_FORCE` are set to ask them for colors.

* For a program that ignores both, save the output with its colors and use `@FILE`: see [saved-output.md](../commands/saved-output.md "mention").
* In PowerShell, write it in quotes, `'@pull.txt'`: an `@` that starts a word has a meaning of its own there.
* The output is read as UTF-8: text that a program writes in another encoding is not drawn right.
* `--colors terminal` is not for Windows: give a file of colors there.

## The SVG

The SVG names its font and does not embed it. It looks right only where DejaVu Sans Mono is installed. The PNG has no such limit.
