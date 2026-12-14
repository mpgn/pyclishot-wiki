---
description: Draw the window with the color scheme that you chose for your terminal, or with the colors of a file.
icon: swatchbook
---

# The colors of your terminal

A theme has colors of its own. To draw the window with the colors of your terminal, the color scheme that you chose for it, give `--colors terminal`:

```bash
pyclishot -o git-colors.png --colors terminal "git log --oneline --graph -8"
```

`pyclishot` asks the terminal that it runs in for the color of its text, the color of its background and its 16 colors, then draws with them. Here is the picture in a terminal that has the Dracula color scheme:

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-colors.png" alt="The output of git log drawn by pyclishot with the colors of a terminal: the window, the text and the colors of the Dracula color scheme"><figcaption></figcaption></figure>

* The window is still the one of `--theme`, with its title bar, its buttons and its prompt: `--theme kali --colors terminal` draws the window of Kali in your colors.
* The window is light when the background of your terminal is lighter than its text. `--light` has nothing to choose here: `pyclishot` refuses it with `--colors`.
* The colors are drawn as your terminal has them, one that is hard to read there too: the picture shows what your terminal shows.
* A terminal has no color for what `pyclishot` draws around the text. The title bar, the border, the background of the picture and the glow get colors that go with yours.

## A file of colors

Where there is no terminal to ask, in a script or in CI, give a file of colors in place of `terminal`. `--save-colors` writes that file:

```bash
pyclishot -o git.png --colors terminal --save-colors mine.json "git log --oneline --graph -8"   # once, in your terminal
pyclishot -o git.png --colors mine.json "git log --oneline --graph -8"                         # then anywhere
```

The file is short, and you can write one by hand. `colors` lists the 16 colors of a terminal in their order: black, red, green, yellow, blue, magenta, cyan and white, then the bright ones.

{% code title="mine.json" %}
```json
{
  "foreground": "#f8f8f2",
  "background": "#282a36",
  "colors": ["#21222c", "#ff5555", "#50fa7b", "#f1fa8c", "#bd93f9", "#ff79c6", "#8be9fd", "#f8f8f2",
             "#6272a4", "#ff6e6e", "#69ff94", "#ffffa5", "#d6acff", "#ff92df", "#a4ffff", "#ffffff"]
}
```
{% endcode %}

## When the terminal does not answer

* Some terminals do not tell their colors, and tmux or screen may not pass the question on. `pyclishot` then says so and draws nothing: run it once outside of them with `--save-colors`, then give the file.
* The terminal has one second to answer. Over a link that is slower than that, `pyclishot` gives up, and the answer that comes too late shows as odd characters at your prompt: give a file of colors there.
* A terminal may tell the color of its text and of its background, and not all of its 16 colors. The ones of the theme are drawn in place of those that are missing, and `pyclishot` says which.
* On Windows, `pyclishot` cannot ask the terminal. `--colors FILE` works there.

## The names of the files

* A file whose name is `terminal` is given as `./terminal`.
* `--save-colors` takes a file of its own: `pyclishot` refuses the name of the picture, and the name of the SVG that it writes next to a PNG.
