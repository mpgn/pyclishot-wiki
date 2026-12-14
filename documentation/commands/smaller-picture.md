---
description: A long output makes a tall picture. Draw its first lines, its last ones, or a narrower terminal.
icon: scissors
---

# A smaller picture

The picture shows all that the command printed, so a long output makes a tall picture. To get a smaller one:

* draw the first lines only: `pyclishot -o help.png --head 20 "mytool --help"` stops after 20 lines of output and marks the cut with a dimmed `…`. The command still runs to its end, with its colors: there is no pipe to `head` to take them away;
* or the last ones with `--tail 20`, or both ends: `--head 5 --tail 10` draws the first 5 lines, a `…`, then the last 10;
* make the terminal narrower with `--cols 90`: programs that fit their output to the terminal print shorter lines, and a line that is longer still goes on at the next one;
* to cut somewhere else, save the output, delete lines from the file, and draw it with `@FILE`: see [saved-output.md](saved-output.md "mention").

```bash
pyclishot -o pytest.png --cols 110 --head 6 --tail 3 "pytest --no-header -v tests/test_svg.py"
```

<figure><img src="https://raw.githubusercontent.com/mpgn/pyclishot/main/examples/pytest/pytest.png" alt="The start and the end of a pytest run drawn by pyclishot, with a mark where lines are missing"><figcaption></figcaption></figure>
