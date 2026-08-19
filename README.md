> **This repository has moved into [esg-toolkit](https://github.com/Keremozdemirra/esg-toolkit).**
>
> CBAM is EU sustainability regulation, and esg-toolkit's own backlog listed it
> as an item from the start. Keeping one project in a repository of its own
> bought separation that nothing needed and cost a second place to look.
>
> `001-embedded-emissions` now lives there as `projects/004-embedded-emissions`,
> unchanged and with its 36 tests. This repository stays readable for its
> history; new work happens in esg-toolkit.

# cbam-calc

The EU's Carbon Border Adjustment Mechanism turns a customs declaration into
a carbon accounting exercise. Importers have to know the emissions embedded in
goods produced in installations they do not own, in countries whose data they
cannot audit, and then buy certificates against them.

This repository holds the calculation pieces of that problem: embedded
emissions from installation data, the deduction for carbon already priced at
origin, the certificate bill under a given ETS price path, and the effect on
landed cost.

**Regulatory caveat, read this first.** CBAM rules, default values, free
allocation phase-out factors and reporting formats are set by EU implementing
acts and have changed repeatedly. Nothing here tracks those releases
automatically. Every regulatory input is an explicit argument with a cited
source and a retrieval date, and none of it is a substitute for the current
legal text or for advice from someone accountable for your declaration.

Each tool lives in its own folder with its own README and its own tests, and
leans on the Python standard library unless a dependency genuinely earns its
place.

## Layout

```
projects/
  NNN-project-name/
    README.md          what it does, how to run it, what it is not
    <package>/         the implementation
    tests/             python3 -m unittest discover -s tests -t .
    examples/          a working input file
    pyproject.toml     dependencies, if any
```

## Roadmap

See [BACKLOG.md](BACKLOG.md).

## Licence

MIT, per project. See [LICENSE](LICENSE).

## Contents

| # | Project | What it does |
| --- | --- | --- |
| 001 | [embedded-emissions](projects/001-embedded-emissions) | Specific embedded emissions per tonne of a CBAM good, resolving the precursor chain and keeping the direct and indirect streams separate throughout. |

