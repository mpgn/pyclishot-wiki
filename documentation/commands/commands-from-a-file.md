---
description: When the commands are many or long, write them in a file, one per line.
icon: file-lines
---

# Commands from a file

When the commands are many or long, write them in a file, one per line, and give the file with `-f`:

{% code title="commands.txt" %}
```text
# commands.txt
git status --short
git log --oneline -3

docker pull ghcr.io/pennyw0rth/netexec
@pull.txt
```
{% endcode %}

```bash
pyclishot -o repo.png -f commands.txt
```

This draws the same picture as:

{% code overflow="wrap" %}
```bash
pyclishot -o repo.png "git status --short" "git log --oneline -3" "docker pull ghcr.io/pennyw0rth/netexec" @pull.txt
```
{% endcode %}

## What the file holds

* A line is a command as you type it at your prompt, with no quotes around it. The spaces at its start and at its end are dropped. A command takes one line: it cannot go on at the next one.
* A line that starts with `@` names the file that holds the output of the command above it, which is a command of the same file. Like a name on the command line, it is looked for from the current directory. [saved-output.md](saved-output.md "mention") tells what such a file is for.
* Blank lines and lines that start with `#` are skipped.
* To read several files one after the other, give `-f` several times.

{% hint style="warning" %}
Give the commands in files or on the command line, not in both: `pyclishot` refuses a command, or an `@FILE`, that is written on the command line next to `-f`. In a picture of several windows, this goes window by window: one window may have its commands in files, and the next one on the command line.
{% endhint %}

## The files that are refused

* The file is a text in UTF-8, or in UTF-16 with its byte order mark, as Windows PowerShell 5 writes it. A file in another encoding is refused, and none of its commands runs.
* A file with control characters, such as the escape sequences of colors, is refused too: it is a saved output, which goes after its command as `@FILE`. With `-f`, each of its lines would be run as a command.
