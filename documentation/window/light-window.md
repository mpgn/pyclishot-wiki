---
description: For a page or a slide with a light background, the same window with dark text on white.
icon: sun
---

# A light window

For a page or a slide with a light background, `--light` draws the same window with dark text on white:

```bash
pyclishot -o git-light.png --light "git log --oneline --graph -8"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/git/git-light.png" alt="The same output of git log drawn by pyclishot in a light window"><figcaption></figcaption></figure>

## Colors that can be read on white

Programs choose their colors for a dark screen. In a light window, a color that is too pale to be read on white is drawn darker, with the same hue. Here is one build log in a dark window, then in a light one:

{% columns %}
{% column width="50%" %}
<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/unicode/unicode.png" alt="A build log with emoji, accents, Japanese and Korean drawn by pyclishot"><figcaption></figcaption></figure>
{% endcolumn %}

{% column width="50%" %}
<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/unicode/unicode-light.png" alt="The same build log drawn by pyclishot in a light window"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Each theme has a light window: see [themes.md](themes.md "mention"). `--light` does not go with `--colors`: the window is then light when the background of your terminal is lighter than its text, as [terminal-colors.md](terminal-colors.md "mention") tells.
