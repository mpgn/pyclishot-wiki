---
description: Sign a picture that you post, with your handle at the right end of the title bar.
icon: at
---

# Your handle in the title bar

To sign a picture that you post, `--social` writes your handle at the right end of the title bar:

```bash
pyclishot -o git-social.png --social @mpgn_x64 "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-social.png" alt="The output of git log drawn by pyclishot, with a handle at the right end of the title bar"><figcaption></figcaption></figure>

The handle is always whole. When it does not fit next to a title that you gave with `-t`, the window gets wider. The title by default, which is the command, is cut shorter.

* In a theme that has its buttons at the right, the handle is written before them: see [themes.md](themes.md "mention").
* In a picture of several windows, the handle is on the first one.
* `--social` writes in the title bar: `pyclishot` refuses it with `--no-topbar`.
