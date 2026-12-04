# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Python 3.15 is supported and tested in CI, beside 3.12 to 3.14.

### Changed

- The `tex` extra requires VecTeX 0.5, whose `render_many` gives the same
  fragments for the same input on every run, and lxml 5 is the floor.
- Development tools are a `dev` dependency group instead of an extra:
  `python -m pip install -e . --group dev` (pip 25.1 or newer).

## [0.3.0] - 2026-10-16

### Added

- A publish workflow: a pushed `v<version>` tag is checked against the package
  version, tested on the full CI matrix, built, checked with `twine check
  --strict`, and uploaded to PyPI by trusted publishing. `docs/development.md`
  describes the release steps.
- Optional `font_family` on plain-text `Circuit.label` calls, so labels can
  use the same typeface as other figure sources.
- `Circuit.to_svg_document()` credits VecWire: the document opens with Dublin
  Core metadata naming "VecWire vX, https://github.com/maiani/vecwire" as its
  creator, as Matplotlib and Inkscape do. The circuit's own tree is unchanged.

### Changed

- Use ty for type checking in development and CI instead of mypy.

### Fixed

- `label(..., color=...)` colours VecTeX fragments again. Since VecTeX 0.3 a
  fragment paints in `currentColor`, which follows the CSS `color`, not the
  `fill` the label group set, so every TeX label came out black: the grey
  `C_J` of `fig1a_cqed.py --tex` among them. A fragment label's group now sets
  `color` too, to the label colour or the circuit's stroke; a fragment rendered
  with a colour of its own keeps it. Plain-text labels are unchanged.

## [0.2.0] - 2026-10-05

### Changed

- **Renamed from cirquit to VecWire.** The distribution and import name is now
  `vecwire` (was `cirquit`), because `cirquit` on PyPI belongs to an unrelated
  quantum-computing platform; the new name joins the `vec` family of its
  siblings. Output is unchanged.

## [0.1.0] - 2026-10-05

### Added

- `Circuit`, an SVG canvas of named, positioned nodes joined by wires, with
  `row()`, `column()` and `nodes()` to declare them, `via` routing, a
  per-circuit or per-wire `corner_radius`, labels from plain text or a VecTeX
  fragment, dashed `box()` enclosures, and `to_svg_document()`, the only
  interface FigWorks needs to place a circuit.
- The symbol library: `capacitor`, `inductor`, `ground`, the bare-X
  `junction`, the boxed `harmonic_junction` for one `cos(mφ)` or `sin(mφ)`
  term, and `harmonic_sum` for a multiharmonic junction.
- Byte-identical output: the core owns number formatting (`.12g`) and
  attribute order.
- Examples reproducing a circuit-QED sketch (`fig1a_cqed.py`) and the junction
  symbol legend (`harmonic_junctions.py`).
- Type information: the package ships `py.typed` and passes `mypy --strict`.
  Label fragments are typed by the structural `vecwire.core.Fragment`
  protocol (`width`, `height`, `to_svg()`), so VecTeX stays optional.
- `vecwire.__version__`, kept equal to the distribution version by a test.
- Package metadata: MIT licence (with a `LICENSE` file), keywords,
  classifiers, and project URLs.

### Changed

- The bare-X `junction` draws its leads on to the centre of the X, so the wire
  runs continuously through the symbol instead of stopping at the square's
  edge.
- Python 3.12 is the minimum supported version, matching VecTeX and VecView.
- The build backend is hatchling, as in the sibling projects; the wheel ships
  `py.typed`.
- Ruff checks the `B`, `E`, `F`, `I`, `N`, `RUF`, `S` and `UP` rule sets, and
  pytest runs with `--strict-config --strict-markers`.
