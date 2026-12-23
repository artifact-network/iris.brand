# iRIS brand kit

Slides charter (PowerPoint, Beamer, revealjs) of iRIS, Horizon Europe
grant 101275935.

- Reference repository: `https://gitlab.in2p3.fr/artifact-network/iris/brand`
- Read-only mirrors: `https://gitlab.cern.ch/artifact-network/iris/brand`, `https://github.com/artifact-network/iris.brand`

## Contents

`slides/` is a charter in the [charter-slides](https://github.com/aghribi/charter-slides) format:

- `iRIS-ppt-template-v1.0.pptx`: the project's official PowerPoint template (author C. Welsch), kept as issued
- `charter.yml`: roles, aliases, restyle
- `_brand.yml`: colours, fonts, logo
- `iris_logo.png`, `iris_watermark.png`: taken from the template layouts
- `build/`: the built extension (formats `iRIS-pptx`, `iRIS-beamer`, `iRIS-revealjs`) and `layouts.pdf`

Look: navy title and section slides with a green-to-blue rail, the iRIS
logo on a paper pill, the EU emblem and funding statement on the title
slide; paper content slides with a short green tab under the title.

Charter facts:

- Colours and fonts are set on the template's master and layouts. Its theme is the stock Office one (Aptos, accent `156082`): ignore it.
- Blue `#0055A5` for text, title slide title `#1F679E`. Greens `#DDF0BD`, `#9DD493`, `#5DB869`.
- Titles Arial Nova Cond, body Arial. Arial Nova Cond ships with Microsoft 365 only: the web slides use Archivo Narrow, the PDF Arial Narrow.
- Layout names do not match what they draw: "Blank-green" is white, "Blank-white" is green. See `slides/build/layouts.pdf`.

## Use

Needs Quarto and uv. Fonts: Arial, plus Arial Nova Cond for PowerPoint.

```sh
uv run <charter-slides>/tools/charter.py deck slides my-talk
cd my-talk && quarto render slides.qmd
```

## Rebuild

After a change to `slides/` (needs Microsoft PowerPoint on macOS and
poppler: PowerPoint draws the backgrounds, so `slides/build/` is
committed):

```sh
uv run <charter-slides>/tools/charter.py build slides
```

The CI checks that the built extension carries the current
`charter.yml` and `_brand.yml`.

Work on a branch, open a merge request on the reference repository.
Release tags `vMAJOR.MINOR[.PATCH]` go on `main` only; the CI then
publishes `main` and the tag to the mirrors.

## Licences

- `charter.yml`, `_brand.yml` and the generated code of `slides/build/`: MIT, see `LICENSE`.
- The iRIS logo and the PowerPoint template (`slides/iRIS-ppt-template-v1.0.pptx`, its renderings in `slides/build/`): all rights reserved, iRIS consortium. Use them for iRIS work only.
- EU emblem: European Commission, under the EU emblem rules (https://commission.europa.eu/resources-partners/european-commission-visual-identity_en).

## Cite

See `CITATION.cff`.
