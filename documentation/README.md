---
description: Clean screenshots of real terminal output, in one command.
icon: terminal
---

# pyclishot

<figure><picture><source srcset=".gitbook/assets/logo-title-dark.png" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/logo-title-light.png" alt="pyclishot, with its logo: an instant photo of a terminal prompt" width="375"></picture><figcaption></figcaption></figure>

`pyclishot` runs your command, records what it prints with its colors, and draws it in a terminal window, dark or light: a PNG ready to post, with an SVG next to it. There is no window to resize and nothing to crop, and every picture has the same look.

It is made mainly for social posts: the picture that you attach to a post on X, LinkedIn or Mastodon. It fits a README, a blog article or slides as well.

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/cover/cover.png" alt="Four terminal windows drawn by pyclishot, one over the other: git grep in the terminal of Ubuntu, a build log with emoji in a light Kali window, pytest in PowerShell and, at the front, git log in the window that pyclishot draws by default"><figcaption><p>Each window is a picture of <code>pyclishot</code>. A <a href="https://github.com/mpgn/pyclishot/blob/main/examples/cover/cover.py">script of the examples</a> puts the four on one canvas.</p></figcaption></figure>

```bash
pipx install pyclishot
pyclishot -o git.png "git log --oneline --graph -8"
```

## Why pyclishot

* **Simple.** One command runs your program and makes the picture. There is no configuration file, no color scheme to tune and no terminal window to resize.
* **Light.** One dependency, the [resvg](https://pypi.org/project/resvg-py/) renderer. No browser, no image library and no font to install: about 2,700 lines of Python, in a wheel under 500 kB.
* **Tested.** More than 600 tests, and a screen emulation that was checked case by case against tmux: the picture shows what a terminal shows, progress bars and cursor moves included.
* **Reviewed.** The code went through several rounds of adversarial review by Claude Fable 5.2, the Mythos-class model of Anthropic. Each finding was reproduced before it was fixed.

## Where to start

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h4><i class="fa-download" style="color:$primary;">:download:</i></h4></td><td><h4>Install</h4></td><td>One command with pipx or uv, and nothing else to install.</td><td><a href="getting-started/install.md">install.md</a></td></tr><tr><td><h4><i class="fa-image" style="color:$primary;">:image:</i></h4></td><td><h4>Your first picture</h4></td><td>Run a command and get its picture, then put several commands in one window.</td><td><a href="getting-started/first-picture.md">first-picture.md</a></td></tr><tr><td><h4><i class="fa-palette" style="color:$primary;">:palette:</i></h4></td><td><h4>The window</h4></td><td>A light window, the window of Kali, PowerShell or Ubuntu, or the colors of your own terminal.</td><td><a href="window/themes.md">themes.md</a></td></tr><tr><td><h4><i class="fa-list" style="color:$primary;">:list:</i></h4></td><td><h4>Options</h4></td><td>Every option in one table, and how a command runs.</td><td><a href="reference/options.md">options.md</a></td></tr></tbody></table>

## What you can draw

<table data-view="cards"><thead><tr><th></th><th data-type="content-ref"></th><th data-type="content-ref"></th><th data-type="content-ref"></th></tr></thead><tbody><tr><td><h4>The commands</h4></td><td><a href="commands/commands-from-a-file.md">commands-from-a-file.md</a></td><td><a href="commands/saved-output.md">saved-output.md</a></td><td><a href="commands/hidden-commands.md">hidden-commands.md</a></td></tr><tr><td><h4>The size</h4></td><td><a href="commands/several-windows.md">several-windows.md</a></td><td><a href="commands/smaller-picture.md">smaller-picture.md</a></td><td><a href="commands/long-lines.md">long-lines.md</a></td></tr><tr><td><h4>The look</h4></td><td><a href="window/light-window.md">light-window.md</a></td><td><a href="window/terminal-colors.md">terminal-colors.md</a></td><td><a href="window/git-branch.md">git-branch.md</a></td></tr></tbody></table>

## Links

* The code and the issues: [github.com/mpgn/pyclishot](https://github.com/mpgn/pyclishot)
* The package: [pypi.org/project/pyclishot](https://pypi.org/project/pyclishot/)
* The saved outputs and the pictures of these pages: [`examples/`](https://github.com/mpgn/pyclishot/tree/main/examples)
