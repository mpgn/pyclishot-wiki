---
description: Some commands only prepare what the next one shows. They run, and the picture has no line of them.
icon: eye-slash
---

# A command that runs and is not drawn

Some commands only prepare what the next one shows: a `git checkout` between the run of the tests before a fix and the run after it. Give the numbers of these commands with `--hidden`: they run in their turn, and the picture has no line of them.

Here are four commands drawn in two windows, then the same four in one window of another theme:

{% tabs %}
{% tab title="Two windows" %}
```bash
pyclishot -o git-hidden.png --git-branch --hidden 2,4 \
    -t "before the fix" "git log --oneline -2" "git checkout -q fix/smb-kerberos" \
    -t "after the fix" "git log --oneline -2" "git checkout -q main"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-hidden.png" alt="Two windows drawn by pyclishot in one picture, titled before the fix and after the fix: git log on the branch main, then git log on the branch fix/smb-kerberos, with no line of git checkout"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="One window" %}
```bash
pyclishot -o git-hidden-solarized-light.png --theme solarized --light --git-branch --hidden 2,4 \
    "git log --oneline -2" "git checkout -q fix/smb-kerberos" \
    "git log --oneline -2" "git checkout -q main"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-hidden-solarized-light.png" alt="The same two git log commands drawn by pyclishot in one light window of the Solarized theme: the prompt of the first one has the branch main, the prompt of the second one the branch fix/smb-kerberos"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

Each picture draws the two `git log` only. The second command and the fourth one, the two `git checkout`, ran and are not in it: the prompt of the second `git log` has the branch that the first `git checkout` went to. [git-branch.md](../window/git-branch.md "mention") has the picture of these four commands with none of them hidden.

## How the commands are counted

* The commands are counted from 1 in the order in which you write them, over all the windows, wherever you write `--hidden`.
* In a file of `-f` too: the numbers count its commands, not its lines. A blank line, a comment and an `@FILE` are not commands.
* Several numbers go in one value, with commas between them, or in the option given again: `--hidden 2,4` or `--hidden 2 --hidden 4`.

{% hint style="warning" %}
In `--hidden 2 4`, the `4` is a command, not a number of the option.
{% endhint %}

## What a hidden command does

* A hidden command runs like the others, and you see what it prints while it runs. If it fails, `pyclishot` says so and still makes the picture: nothing in the picture shows that it failed.
* Each command runs in a shell of its own: a `cd`, or a variable that a hidden command sets, is gone when the next command starts. Hide a command for what it leaves behind: a branch, files.
* A program that a hidden command leaves running in the background ends when the terminal of that command closes, as [how-a-command-runs.md](../reference/how-a-command-runs.md "mention") tells.
* The file of an `@FILE` is read before the first command runs: a hidden command cannot write it.
* By default the title of the window is the first command that is drawn.

## What is refused

`pyclishot` refuses, before a command runs:

* a number that no command has;
* a window whose commands are all hidden;
* a hidden command that has an `@FILE`: it would not run, and would not be drawn.
