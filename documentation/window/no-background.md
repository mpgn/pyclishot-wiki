---
description: Draw the window alone, with no gradient and no glow around it.
icon: square-dashed
---

# The window alone

`--no-background` draws the window alone, with no gradient and no glow around it:

```bash
pyclishot -o git-no-background.png --no-background "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-no-background.png" alt="The output of git log drawn by pyclishot in a window alone, with nothing around it"><figcaption></figcaption></figure>

The picture is as small as the window, and the PNG is transparent around its round corners, and between two windows: a site that does not keep the transparency fills them with a color of its own.

For two windows in one picture, see [several-windows.md](../commands/several-windows.md "mention").
