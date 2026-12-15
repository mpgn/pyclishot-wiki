---
description: One command, with Python 3.11 or later. There is nothing else to install.
icon: download
---

# Install

With Python 3.11 or later:

{% tabs %}
{% tab title="pipx" %}
```bash
pipx install pyclishot
```
{% endtab %}

{% tab title="uv" %}
```bash
uv tool install pyclishot
```
{% endtab %}

{% tab title="uvx" %}
To try `pyclishot` without installing it, `uvx` fetches it and runs it:

```bash
uvx pyclishot -o git.png "git log --oneline --graph -8"
```
{% endtab %}

{% tab title="pip" %}
In a virtual environment:

```bash
pip install pyclishot
```
{% endtab %}

{% tab title="poetry" %}
In a project that Poetry manages, add `pyclishot` to the development dependencies and run it with `poetry run`:

```bash
poetry add --group dev pyclishot
poetry run pyclishot -o git.png "git log --oneline --graph -8"
```
{% endtab %}
{% endtabs %}

To get the latest release later, run `pipx upgrade pyclishot`, `uv tool upgrade pyclishot` or `pip install --upgrade pyclishot`. The [news](../project/news/README.md) say what each release brought.

There is nothing else to install. `pyclishot` does not use a browser, and its font (DejaVu Sans Mono) ships with the package.

{% hint style="info" %}
On Windows there is no pseudo-terminal: [limits.md](../reference/limits.md "mention") tells what changes there.
{% endhint %}

## What's next?

{% content-ref url="first-picture.md" %}
[first-picture.md](first-picture.md)
{% endcontent-ref %}
