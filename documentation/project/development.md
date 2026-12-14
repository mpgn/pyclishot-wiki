---
description: Get the code, run the tests, and the license of pyclishot.
icon: code
---

# Development and license

## Development

```bash
git clone https://github.com/mpgn/pyclishot && cd pyclishot
uv sync
uv run pytest
uv run ruff check
```

The tests draw the saved outputs of `examples/` and compare the result with the SVG and PNG stored there. After a change to the drawing, draw them again with the commands of [`examples/README.md`](https://github.com/mpgn/pyclishot/blob/main/examples/README.md), look at the new pictures, then commit them.

## License

BSD 2-Clause: see [LICENSE](https://github.com/mpgn/pyclishot/blob/main/LICENSE). The DejaVu Sans Mono fonts in `src/pyclishot/fonts/` keep [their own license](https://github.com/mpgn/pyclishot/blob/main/src/pyclishot/fonts/LICENSE).
