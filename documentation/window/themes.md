---
description: The same window in other colors, with the prompt of another shell, or the window of another terminal.
icon: palette
---

# The window of another terminal

By default, `pyclishot` draws a window with the three dots of a Mac. `--theme` draws the same window in other colors or with the prompt of another shell, or the window of another terminal, with its title bar, its prompt and its colors.

{% hint style="info" %}
A theme is a look, and nothing more. The command still runs in your own shell, on your machine: `--theme powershell` does not run PowerShell.
{% endhint %}

## The themes

{% tabs %}
{% tab title="mac" %}
The default: three colored dots, the first command as the title, and a green `❯` before each command.

```bash
pyclishot -o git.png "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git.png" alt="The output of git log drawn by pyclishot in the window that it draws by default"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="mac-brown" %}
The window of `mac` in other colors: a charcoal window on a brown background, with a title bar of the same color and softer colors for the text. The title is as bright as the text, and a green `$` comes before each command.

```bash
pyclishot -o git-mac-brown.png --theme mac-brown "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-mac-brown.png" alt="The output of git log drawn by pyclishot in a charcoal window with the three dots of a Mac, on a brown background, after a dollar prompt"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="dracula" %}
The window of `mac` in the colors of the [Dracula](https://draculatheme.com) color scheme: a dark blue-gray window, with its pink, its purple, its green and its pale yellow. What a program writes in blue is purple there, and what it writes in purple is pink, as in a terminal that has the scheme. With `--light`, the colors of Alucard, the light scheme of Dracula, on a cream window.

```bash
pyclishot -o git-dracula.png --theme dracula "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-dracula.png" alt="The output of git log drawn by pyclishot in the colors of the Dracula color scheme: a dark blue-gray window, pale yellow hashes, green and cyan names"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="solarized" %}
The window of `mac` in the colors of the [Solarized](https://ethanschoonover.com/solarized/) color scheme: a dark teal window, or a cream one with `--light`. Solarized is soft on purpose: its text and its title have less contrast than in the other themes. A few of its colors would be too faint in a picture: they are a little lighter on the dark window, a little darker on the light one.

```bash
pyclishot -o git-solarized-light.png --theme solarized --light "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-solarized-light.png" alt="The output of git log drawn by pyclishot in the colors of Solarized Light: a cream window, gray-blue text, mustard hashes"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="kali" %}
The terminal of Kali Linux. The prompt takes two lines, `┌──(kali㉿kali)-[~]` then `└─$`, and the command has the colors that zsh gives it there: the names of the programs and the options in green, a text in quotes in yellow.

```bash
pyclishot -o git-kali.png --theme kali "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-kali.png" alt="The output of git log drawn by pyclishot in the window of the Kali Linux terminal, after its prompt on two lines"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="exegol" %}
The shell of [Exegol](https://exegol.com) in the window of `mac`, on a violet background: Exegol runs in the terminal of your system, and has no window of its own. The prompt is the one of its zsh, `[Dec 10, 2026 - 09:26:28 (CET)] exegol-pentest workspace #`: the date and the time at which the command was run, in red, then the name of the container and the folder. The names of the programs are green and a text in quotes is yellow.

```bash
pyclishot -o git-exegol.png --theme exegol "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-exegol.png" alt="The output of git log drawn by pyclishot after the prompt of Exegol: the date and the time in red between brackets, then exegol-pentest and the folder"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="powershell" %}
PowerShell in Windows Terminal, on black. The prompt is `PS C:\>`, the names of the programs are yellow and the options gray.

```bash
pyclishot -o git-powershell.png --theme powershell "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-powershell.png" alt="The output of git log drawn by pyclishot in a black PowerShell window, after the PS prompt"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="bash" %}
bash in the terminal of Ubuntu: its aubergine window, and the prompt `user@ubuntu:~$` in green and blue.

```bash
pyclishot -o git-bash.png --theme bash "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-bash.png" alt="The output of git log drawn by pyclishot in the aubergine window of the Ubuntu terminal, after the prompt of bash"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

## What a theme changes, and what it does not

* The prompt is the one of a new install: the names `kali`, `user` and `exegol-pentest`, the folders `~` and `workspace`. Nothing in it comes from your machine, but the date and the time of `exegol`, and the git branch that `--git-branch` adds.
* The title is the one that the terminal gives its window, `kali@kali: ~` for example. In `mac-brown`, `dracula` and `solarized` it is the first command, as in `mac`. `-t` writes another one.
* The other options do what they do in the default window. `--light` draws the light window of the theme, and `--social` writes your handle before the buttons.

## The date of exegol

`exegol` writes when each command was run: the date and the time of your machine when the command starts, with the short name of its time zone, or its distance from UTC, `+01`, on Windows, which has no short name. A saved output has the date and the time at which the picture is drawn.

To draw the same picture each time, give a date in `SOURCE_DATE_EPOCH`, in seconds since 1970, as for a build that can be done again:

```bash
SOURCE_DATE_EPOCH=43168340017 pyclishot --theme exegol ...
```

This writes `[Dec 13, 3337 - 13:33:37 (UTC)]` before each command.

## The colors of dracula and solarized

In a terminal, Dracula and Solarized have colors that cannot be read on their own window: the bright black of Solarized is the color of its dark background. `dracula` and `solarized` are made for a picture: each of the 16 colors can be read there. A bright color is drawn as the plain one, bright white apart: it is the strongest color of the window.

To draw the colors of a scheme exactly as a terminal has them, give them in a file with `--colors`: see [terminal-colors.md](terminal-colors.md "mention").
