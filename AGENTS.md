# Agent setup

This repository is a Quarkdown theme — `.qd` sources, CSS and images — plus an
optional HTML postprocessor. It is not a Python package and has nothing to
install globally. Do not add a build system, a package manifest, or a
dependency on any sibling repository. It needs Quarkdown 2.0.0 to 2.5.1; it does
not build with 2.6.0 or later.

## Use it in a document

1. Read `README.md`, in particular § Quick start and § Quarkdown-specific
   gotchas. The gotchas are not style advice; ignoring them produces silently
   broken output.
2. Add the theme at `themes/fau-lme/` next to the consuming `main.qd`, as a git
   submodule or a plain copy. Write `main.qd`, `metadata.qd` and
   `frontmatter/cover.qd` from the Quick start snippets; the `quarkdown create`
   wizard does not know this theme.
3. Run `themes/fau-lme/scripts/install-csl.sh` so `.lmebibliography` resolves its
   style: once per Quarkdown installation and again after every Quarkdown upgrade,
   because it writes into Quarkdown's own `quarkdown-core.jar`.
4. Build with `quarkdown c main.qd --pdf --strict --timeout 120`. Without
   `--strict`, errors only appear as boxes inside the document; the default
   timeout is 30 seconds.

Institution branding lives in `assets/`. Two files are FAU / LME property and
carved out of the MIT license — see `assets/LOGO-PROVENANCE.md` before copying
this theme anywhere outside an FAU context. `assets/csl/lme-alpha.csl` is
CC-BY-SA 3.0, not MIT; keep its `<rights>` element.

## Contributing

```bash
pip install -r requirements-dev.txt
pytest tests/ -q          # 167 tests
scripts/test.sh           # builds both examples end to end; CI does not
shellcheck scripts/*.sh tests/*.sh
```

The layout follows the chair's LaTeX class `lmedoc.cls`. When a rendering
question comes up, that class is the ground truth, not preference. A deliberate
deviation belongs in `README.md` § Deliberate deviations from `lmedoc.cls` with
its reason; a difference that is not listed there counts as a bug.

Never put real personal data into fixtures or examples: no names, birth dates,
supervisors, or thesis titles. `example/` uses `Sample Author` and
`Example City`; keep it that way. In new test fixtures use neutral acronyms
(`HTTP`, `DOI`, `TCP/IP`), not terms from any particular document. Some older
fixtures still carry such terms; do not copy them.

Every change that alters rendered output needs a `CHANGELOG.md` entry under
Unreleased.
