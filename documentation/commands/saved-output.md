---
description: Draw an output without running its command, with @ and the name of the file that holds it.
icon: floppy-disk
---

# Draw an output you saved

To draw an output without running its command, put `@` and the name of the file that holds the output after the command:

```bash
pyclishot -o docker.png -t "docker - ghcr.io/pennyw0rth/netexec:latest" \
    --highlight ghcr.io/pennyw0rth/netexec \
    "docker pull ghcr.io/pennyw0rth/netexec" @pull.txt \
    "docker run --rm -it -v nxc:/root/.nxc ghcr.io/pennyw0rth/netexec" @run.ansi
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/docker/docker.png" alt="A docker pull and a docker run drawn in one window by pyclishot"><figcaption></figcaption></figure>

Each command is drawn on a line of its own, after a green `❯`. `--highlight` shows a part of these lines in cyan: here, the name of the image in both.

Use this for a command you cannot run again, for an output that comes from another machine, or to edit the output first. One window can mix commands that run and commands with a saved output. The files of all the pictures of these pages are in [`examples/`](https://github.com/mpgn/pyclishot/tree/main/examples).

{% hint style="info" %}
The file holds the output only, not the command. The command is the word before `@FILE`: it is drawn, and it does not run.
{% endhint %}

## Save an output with its colors

Most programs turn their colors off when their output goes to a file. To save an output with its colors, use one of these:

* the program's own option, such as `--color=always` for git, ls and grep;
* the `FORCE_COLOR` variable, which many tools read: `FORCE_COLOR=1 mytool > out.ansi 2>&1`;
* a pseudo-terminal: `script -qc 'mytool' /dev/null > out.ansi` on Linux, `script -q out.ansi mytool` on macOS.

## Shorten a long output

To shorten a long output, delete lines from the file and leave a line that holds only `…` where you cut: it is drawn dimmed.

To cut the first lines or the last ones without a file, see [smaller-picture.md](smaller-picture.md "mention").
