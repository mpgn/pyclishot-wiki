---
description: Every option of pyclishot, in one table.
icon: list
---

# Options

{% code title="Usage" overflow="wrap" %}
```
pyclishot -o FILE [-t TITLE]... [-H TEXT]... [--head N] [--tail N] [--hidden N[,N...]]... [--cols N] [--scale N] [--theme NAME] [--light] [--colors terminal|FILE] [--save-colors FILE] [--git-branch] [--git-branch-custom NAME] [--no-background] [--no-topbar] [--social HANDLE] [-f FILE]... [COMMAND [@FILE]]...
```
{% endcode %}

`pyclishot --help` prints the options too.

## The files

| Option | Effect |
| --- | --- |
| `-o FILE`, `--out FILE` | The PNG to write. An SVG with the same name is written next to it. If `FILE` ends in `.svg`, only the SVG is written. |
| `-f FILE`, `--file FILE` | Read the commands from `FILE`, one per line, as if each line were given in quotes on the command line. A line may be the `@FILE` of the command above it. Blank lines and lines that start with `#` are skipped. Repeat the option to read several files. In a picture of several windows, the commands of `FILE` go in the window of the `-t` before it. Not with commands on the command line for the same window. See [commands-from-a-file.md](../commands/commands-from-a-file.md "mention"). |

## What is drawn

| Option | Effect |
| --- | --- |
| `-t TITLE`, `--title TITLE` | The window title. The part after ` - ` (a dash between two spaces) is shown in cyan. By default the title is the first command, in one color, cut short when the title bar has no room for all of it. With the theme of another terminal, it is the title that this terminal gives its window. Give `-t` again to open another window under the first one, in the same picture: it has that title and shows the commands that follow it. See [several-windows.md](../commands/several-windows.md "mention"). |
| `-H TEXT`, `--highlight TEXT` | Show `TEXT` in cyan where a command contains it: the name of an image or of a host, for example. Only the lines of the commands change, not what they print. Repeat the option to give several texts. Write a text that starts with a dash as `--highlight=--rm`. |
| `--head N` | Draw the first `N` lines only of what each command prints. A dimmed `…` marks the cut. See [smaller-picture.md](../commands/smaller-picture.md "mention"). |
| `--tail N` | Draw the last `N` lines only. With `--head`, the first lines and the last ones are drawn, with the `…` between them. |
| `--hidden N[,N...]` | Run the commands that have these numbers, but do not draw them: neither the command nor what it prints. `--hidden 2,4` hides the second command and the fourth one. The commands are counted from 1, in the order in which you give them, over all the windows. For a command that only prepares what the next one shows: a `git checkout` between two runs of the tests, for example. Repeat the option to give more numbers. See [hidden-commands.md](../commands/hidden-commands.md "mention"). |

## The size

| Option | Effect |
| --- | --- |
| `--cols N` | Fix the width of the terminal at `N` columns: the commands see it, and a longer line goes on at the start of the next one, be it a line of the output or the command itself. Without this option, the commands see 120 columns and a longer line is kept whole: the window gets wider for it, up to 210 columns. A command that is longer still is cut at the width of the output, 120 columns at least. See [long-lines.md](../commands/long-lines.md "mention"). |
| `--scale N` | Size of the PNG. `1` is the natural size. `2`, the default, has twice as many pixels in each direction and stays sharp on high-density screens. |

## The window

| Option | Effect |
| --- | --- |
| `--theme NAME` | Draw another window in place of `mac`, the default: `mac-brown`, `dracula` or `solarized`, the same window in other colors, `exegol`, the same window with the prompt of Exegol, or the window of another terminal, `kali`, `powershell` or `bash`. The title bar with its buttons, the prompt before each command, the colors of the text and the colors of a command as it is typed are the ones of that terminal. The command still runs in your own shell. See [themes.md](../window/themes.md "mention"). |
| `--light` | Draw a light window: dark text on white, or on cream in `dracula` and `solarized`. Each theme has one. Not with `--colors`: the window is then light when the background of these colors is lighter than their text. |
| `--colors terminal` | Draw the window with the colors of the terminal that `pyclishot` runs in, in place of the ones of the theme: the color of its text, the color of its background and its 16 colors, as you see them there. The title bar, the buttons and the prompt stay the ones of `--theme`. Where there is no terminal, or one that does not tell its colors, `pyclishot` says so and draws nothing. See [terminal-colors.md](../window/terminal-colors.md "mention"). |
| `--colors FILE` | The same, with the colors that `FILE` holds: a file that `--save-colors` wrote, or one that you wrote in the same way. For a script, for CI, and for a terminal that does not tell its colors. |
| `--save-colors FILE` | With `--colors`, write the colors of the picture in `FILE`, for `--colors FILE`. |
| `--git-branch` | Write the git branch of the current folder in the prompt, where the shell of the theme shows one: `main ❯` in the default window, `user@ubuntu:~ (main)$` in `bash`. `pyclishot` asks git for it before each command: after a command that changes the branch, the prompt has the new one. Where no branch is checked out, the prompt has the short hash of the commit. Outside a git repository, `pyclishot` says so and draws nothing. See [git-branch.md](../window/git-branch.md "mention"). |
| `--git-branch-custom NAME` | The same, with `NAME` as the branch: git is not asked. For an output that was saved on another branch, or for a folder that is not a git repository. Not with `--git-branch`. |
| `--social HANDLE` | Write `HANDLE`, your name on a social network for example, at the right end of the title bar, in the color of the title: before the buttons, in a theme that has them there. It is kept whole: a title given with `-t` widens the window when the two do not fit, and the title by default is cut shorter. In a picture of several windows, it is on the first one. See [social-handle.md](../window/social-handle.md "mention"). |
| `--no-topbar` | Draw the window with no title bar: no buttons and no title, the window starts with the first command. The picture is that much lower. Not with `-t` or `--social`, which write in the title bar. |
| `--no-background` | Draw the window alone, with no gradient and no glow around it. The picture is as small as the window, and the PNG is transparent around its round corners, and between two windows: a site that does not keep the transparency fills them with a color of its own. |
