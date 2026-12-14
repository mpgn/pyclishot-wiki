---
description: Write a title or your handle in the title bar, leave the bar out, or draw the window alone.
icon: window-maximize
---

# The title bar and the background

## The title

By default the title is the first command, in one color, cut short when the title bar has no room for all of it. With the theme of another terminal, it is the title that this terminal gives its window.

`-t` writes another title. The part after ` - ` (a dash between two spaces) is shown in cyan:

```bash
pyclishot -o docker.png -t "docker - ghcr.io/pennyw0rth/netexec:latest" \
    "docker pull ghcr.io/pennyw0rth/netexec" @pull.txt
```

Give `-t` again to open another window under the first one, in the same picture: see [several-windows.md](../commands/several-windows.md "mention").

## Your handle in the title bar

To sign a picture that you post, `--social` writes your handle at the right end of the title bar:

```bash
pyclishot -o git-social.png --social @mpgn_x64 "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-social.png" alt="The output of git log drawn by pyclishot, with a handle at the right end of the title bar"><figcaption></figcaption></figure>

The handle is always whole. When it does not fit next to a title that you gave with `-t`, the window gets wider. The title by default, which is the command, is cut shorter.

## A window with no title bar

For a picture that shows the lines and nothing else, `--no-topbar` leaves out the title bar, with its three dots and its title:

```bash
pyclishot -o git-no-topbar.png --no-topbar "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-no-topbar.png" alt="The output of git log drawn by pyclishot in a window that has no title bar"><figcaption></figcaption></figure>

`-t` and `--social` write in the title bar: `pyclishot` refuses them with `--no-topbar`.

## The window alone

`--no-background` draws the window alone, with no gradient and no glow around it:

```bash
pyclishot -o git-no-background.png --no-background "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-no-background.png" alt="The output of git log drawn by pyclishot in a window alone, with nothing around it"><figcaption></figcaption></figure>

The picture is as small as the window, and the PNG is transparent around its round corners, and between two windows: a site that does not keep the transparency fills them with a color of its own.
