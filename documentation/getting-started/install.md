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
{% endtabs %}

There is nothing else to install. `pyclishot` does not use a browser, and its font (DejaVu Sans Mono) ships with the package.

{% hint style="info" %}
On Windows there is no pseudo-terminal: [limits.md](../reference/limits.md "mention") tells what changes there.
{% endhint %}

## What's next?

{% content-ref url="first-picture.md" %}
[first-picture.md](first-picture.md)
{% endcontent-ref %}
