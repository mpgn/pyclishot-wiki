---
description: The output is written to a screen as a terminal does it, and the picture shows the lines that this screen ends up with.
icon: paintbrush
---

# How the output is drawn

The output is written to a screen as a terminal does it, and the picture shows the lines that this screen ends up with.

## Progress bars and spinners

A program that goes back to write over a line, or over the lines above it, shows its last state only: carriage returns, cursor moves and erasures are obeyed, and so are the rows that a program keeps still while the others scroll, as `apt` does for the bar at the bottom of the screen.

## Colors

The 16 ANSI colors use the palette of the theme, dark or light. 256-color and 24-bit colors are drawn as they are. In a light window, the ones that are too pale to be read on white are darkened. With `--colors`, the 16 colors are the ones of your terminal, and no color is darkened.

Bold is kept. Dim text is gray, and a dim text that has a color keeps it: the color is drawn nearer to the one of the window, as far as it can still be read. Concealed text is left blank. Background colors, italic, underline and reverse video are not drawn.

## Wide characters

A Chinese, Japanese or Korean character takes two columns, and so do most emoji, as in a terminal.

## Links and handles

In text that has no color of its own, URLs have the blue of the theme and `@handles` its purple. With `--colors`, a URL keeps the color of the text when the blue of your terminal is hard to read on its background, and a handle when its purple is.

## The sign of Kali

The `㉿` of the Kali prompt is not in the font of `pyclishot`. It is drawn as a shape, a K in a circle: the prompt is the same on every machine, with no font to install.

## Clearing

When a command clears the screen, the picture shows what was printed after that.

## Boxes and trees

The line-drawing character set that `pstree -G` and older programs switch to is drawn with the box characters of Unicode.

## Other escape sequences

Window titles, hyperlinks and the rest are dropped.

## Docker layers

In a saved output of `docker pull` or `docker push`, each layer keeps one line with its last status.

## Size

The window is as wide as its longest line: at least 60 columns, and at most 210 unless `--cols` gives a wider terminal. The windows of one picture are as wide as the widest of them. It is as tall as the output is long: [smaller-picture.md](../commands/smaller-picture.md "mention") tells how to shorten it.
