---
description: The shell, the terminal and the input of a command that pyclishot runs.
icon: gears
---

# How a command runs

## The shell and the terminal

* It is run from the current directory by your shell, the one that `$SHELL` names (`sh` if there is none). Write it as you type it at your prompt, with its pipes and its `&&`.
* That shell is not an interactive one: the aliases that yours loads for interactive use only are not there.
* Its terminal is 120 columns wide, or as wide as `--cols` says, and 50 lines high. Both what it prints normally and its error messages are recorded.
* Pagers are off (`PAGER`, `GIT_PAGER` and `MANPAGER` are set to `cat`), and `TERM` is set to `xterm-256color` when it is unset or `dumb`.

## What it reads

It reads what you type. Where nobody types (in a script, in a pipeline, in CI), it reads the input of `pyclishot` instead: `echo y | pyclishot ...` answers a question, and at the end of that input a question gets no answer and does not block the script.

A program that asks on the terminal and not on its input, as `ssh` and `sudo` do for a password, has no terminal to ask on there: it fails at once, as in any script that no terminal started. Its output still goes to a terminal, but a program that wants one for its input too refuses to start: `docker run -it` says `the input device is not a TTY`. Write `docker run -t` there.

## When it ends

* The recording stops when the command ends. A program that it left running in the background has one more second for what it still prints. Its terminal then closes, as when you close a terminal window: this ends the program, unless it was started to outlive its terminal (`nohup`, `setsid`).
* An interrupt signal sent to `pyclishot` is passed on to the command as Ctrl-C, and the picture is still made. In a script, this draws a command that never ends: `timeout -s INT 5 pyclishot -o ping.png "ping localhost"`.
* If it fails, `pyclishot` says so and still makes the picture.

{% hint style="info" %}
On Windows there is no pseudo-terminal, and commands are run by `cmd.exe` with their output in a pipe: see [limits.md](limits.md "mention").
{% endhint %}
