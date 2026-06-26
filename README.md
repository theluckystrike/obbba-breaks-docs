# obbba-breaks-docs

MkDocs Material documentation site for the [`obbba-breaks`](https://github.com/theluckystrike/taxbreakcalc)
Rust crate — the OBBBA individual income-tax breaks: the increased (permanent)
standard deduction plus the temporary overtime/tips above-the-line deductions
(2025–2028).

**Live docs:** <https://theluckystrike.github.io/obbba-breaks-docs/>

The crate is the calculation core behind the
[TaxBreakCalc tax-break calculator](https://taxbreakcalc.com/).

## Build locally

```bash
pip install -r requirements.txt
mkdocs serve
# → http://127.0.0.1:8000
```

## Publish

The site is built and deployed automatically by GitHub Actions
(`.github/workflows/ci.yml`) on every push to `main`. GitHub Pages serves the
build artifact directly (Pages build type = workflow).
