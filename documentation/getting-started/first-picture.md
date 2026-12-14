---
description: Run a command and get its picture, a PNG with an SVG next to it.
icon: image
---

# Your first picture

```bash
pyclishot -o git.png "git log --oneline --graph -8"
```

This runs `git log` and writes two files: `git.png`, the picture below, and `git.svg`.

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git.png" alt="The output of git log drawn by pyclishot"><figcaption></figcaption></figure>

The command runs in a terminal of its own, so it prints its colors as it does on your screen. You see its output while it runs. If it asks a question you can answer, and Ctrl-C stops the command, not `pyclishot`: the picture shows what was printed until then.

## Several commands in one window

To put several commands in one window, give them one after the other:

```bash
pyclishot -o repo.png "git status --short" "git log --oneline -3"
```

Each command is drawn on a line of its own, after a green `❯`, with what it prints under it.

## What's next?

{% content-ref url="../commands/commands-from-a-file.md" %}
[commands-from-a-file.md](../commands/commands-from-a-file.md)
{% endcontent-ref %}

{% content-ref url="../window/themes.md" %}
[themes.md](../window/themes.md)
{% endcontent-ref %}

{% content-ref url="../reference/options.md" %}
[options.md](../reference/options.md)
{% endcontent-ref %}
