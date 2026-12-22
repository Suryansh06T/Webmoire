# Webmoire

Interactive notes for **ASP211.1 — Statistical Mechanics** at IISER Tirupati.

**Live notes:** https://suryansh06t.github.io/Webmoire/

The notes are written in Markdown with LaTeX math and rendered into a single static, self-contained HTML page using [Pandoc](https://pandoc.org/) and [MathJax](https://www.mathjax.org/). The layout uses a compact dark theme so equations and derivations stay readable during revision.

## Topics covered

- Ideas and why statistical mechanics is needed
- The a-priori axiom of equal a priori probabilities
- Ensembles and the counting of microstates
- Interactions, heat, and work
- Temperature and thermal equilibrium

## Files

| File | Description |
| --- | --- |
| `index.html` | Rendered notes (open directly in a browser or visit the live link) |
| `style.css` | Dark stylesheet used by the page |

## Local preview

No build step is required to read the notes. Clone the repository and open `index.html`, or serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

To rebuild the HTML from the Markdown source, run Pandoc with `--mathjax` and the `style.css` link. The raw Markdown also lives in [Statistical-Mechanics-Notes](https://github.com/Suryansh06T/Statistical-Mechanics-Notes).

## License

MIT
