---
description: A before and an after, or the same command on two machines, in one picture.
icon: window-restore
---

# Several windows in one picture

To show a before and an after, or the same command on two machines, give `-t` several times. The first `-t` is the title of the first window. Each `-t` after it opens a new window under the one before, with that title and the commands that follow it:

```bash
pyclishot -o windows.png \
    -t "pytest - before the fix" "pytest -q" @before.ansi \
    -t "pytest - after the fix" "pytest -q" @after.ansi
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/windows/windows.png" alt="Two windows drawn by pyclishot in one picture, one under the other: a pytest run that fails, titled before the fix, then the run that passes, titled after the fix"><figcaption></figcaption></figure>

* The windows are on one background, one under the other, and all as wide as the widest of them.
* The first `-t` may be written anywhere before the second one, as in a picture of one window. From the second one on, the place of a `-t` matters: the commands that follow it, their `@FILE` and the files of `-f` go in its window, up to the next `-t`.
* Each window has commands: `pyclishot` refuses a `-t` that no command follows.
* The other options go for all the windows: one theme, one width, the same `--head` and `--tail`. `--social` writes your handle on the first window only.
* The commands run in the order of the command line, window after window.
* With `--no-background`, the picture is transparent between two windows.
* Each window has a title bar: `--no-topbar` is not for these pictures. For a window with nothing written in its bar, give `-t ""`.

{% hint style="info" %}
To run a command between two windows without drawing it, a `git checkout` for example, see [hidden-commands.md](hidden-commands.md "mention").
{% endhint %}
