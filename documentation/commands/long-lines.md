---
description: A line that is longer than the terminal is not cut in two. The window gets wider for it.
icon: arrows-left-right
---

# Long lines

A line that is longer than the terminal is not cut in two: the window gets wider for it, up to 210 columns. This goes for the command too.

```bash
pyclishot -o grep.png 'git grep -n "^def " src/pyclishot/cli.py'
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/grep/grep.png" alt="The output of git grep drawn by pyclishot: two lines longer than 120 columns are whole, in a window as wide as the longest one"><figcaption></figcaption></figure>

The command still runs in a terminal of 120 columns. A program that fits its output to the terminal, as `pytest` does with its rules and `ls` with its columns, prints it 120 columns wide, however wide the window gets.

A command that is too long for 210 columns cannot be kept whole, so it does not widen the window. It goes on at the next line where the longest line of the output ends, or after 120 columns when the output is narrower.

## Fix the width

To fix the width, give `--cols N`: the command sees a terminal of `N` columns, the window is no wider, and a longer line goes on at the start of the next one.
