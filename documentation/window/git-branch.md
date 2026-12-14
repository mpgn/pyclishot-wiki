---
description: Write the git branch of the folder in the prompt, where the shell of the theme shows one.
icon: code-branch
---

# The git branch in the prompt

A shell can show the git branch of the folder in its prompt. To draw it, give `--git-branch`:

```bash
pyclishot -o git-branch.png --git-branch \
    "git log --oneline -2" \
    "git checkout -q fix/smb-kerberos" \
    "git log --oneline -2" \
    "git checkout -q main"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-branch.png" alt="Four git commands drawn by pyclishot: the prompt of the first two has the branch main in purple, and after git checkout the prompt of the last two has the branch fix/smb-kerberos"><figcaption></figcaption></figure>

## The prompt of each theme

`pyclishot` asks git for the branch of the current folder before each command, and writes it where the shell of the theme shows a branch:

| Theme                         | The prompt on the branch `main`                                     |
| ----------------------------- | ------------------------------------------------------------------- |
| `mac`, `dracula`, `solarized` | `main ❯`                                                            |
| `mac-brown`                   | `main $`                                                            |
| `kali`                        | `┌──(kali㉿kali)-[~]-[main]`, then `└─$` on the next line           |
| `exegol`                      | `[Dec 10, 2026 - 09:26:28 (CET)] exegol-pentest workspace (main) #` |
| `powershell`                  | `PS C:\ [main]>`                                                    |
| `bash`                        | `user@ubuntu:~ (main)$`                                             |

The prompts of Kali and of Exegol show no branch. For `kali` the place is a choice of `pyclishot`: at the end of the first line, in yellow, between brackets like the ones of the folder, close to what several of those who add a branch to that prompt do. `exegol` writes it as `gentoo` does, the theme of oh-my-zsh that Exegol starts from.

## What git is asked

* git is asked before each command. A command that changes the branch is drawn on the branch where you typed it, and the next command on the new one.
* Where no branch is checked out, only a commit, the prompt has the short hash of that commit.
* Outside a git repository, and on a machine that has no git 2.22 or later, `pyclishot` says so and draws nothing.
* If a command takes the repository away, by deleting `.git` for example, the picture is still drawn: the prompts of the commands that follow show no branch, and `pyclishot` says so.
* The prompt has the name of the branch, and none of the marks that a shell may add to it for the files that changed.

To change the branch without drawing the `git checkout`, see [hidden-commands.md](../commands/hidden-commands.md "mention").

## A name that you give

To write a name without asking git, give `--git-branch-custom main`. Use it with a saved output: `--git-branch` gives it the branch of the moment the picture is drawn, which may not be the one where the output was saved. It also draws a branch outside a git repository.

* The two options do not go together: the prompt shows the branch that git tells, or the name that you give.
* Each option goes for all the windows of a picture: with a name, each prompt has that name.
