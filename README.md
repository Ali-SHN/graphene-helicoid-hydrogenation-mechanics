# Hydrogenation-controlled mechanics of graphene helicoids

[![DOI](https://img.shields.io/badge/DOI-10.1039%2FC9CP01361J-0b7285)](https://doi.org/10.1039/C9CP01361J)
[![Journal](https://img.shields.io/badge/PCCP-2019-8a2be2)](https://pubs.rsc.org/en/content/articlelanding/2019/cp/c9cp01361j)
[![LAMMPS](https://img.shields.io/badge/engine-LAMMPS-d62728)](https://www.lammps.org/)
[![Git LFS](https://img.shields.io/badge/data-Git%20LFS-f05032)](https://git-lfs.com/)
[![Repository checks](https://github.com/Ali-SHN/graphene-helicoid-hydrogenation-mechanics/actions/workflows/repository-checks.yml/badge.svg)](https://github.com/Ali-SHN/graphene-helicoid-hydrogenation-mechanics/actions/workflows/repository-checks.yml)

Simulation inputs, atomic structures, interaction potentials, and recorded response artifacts associated with:

> A. Sharifian, A. Moshfegh, A. Javadzadegan, H. Hassanzadeh Afrouzi, M. Baghani and M. Baniassadi, “Hydrogenation-controlled mechanical properties in graphene helicoids: exceptional distribution-dependent behavior,” *Physical Chemistry Chemical Physics*, **21** (2019), 12423–12433. [https://doi.org/10.1039/C9CP01361J](https://doi.org/10.1039/C9CP01361J)

![Graphical abstract showing graphene-helicoid geometries and hydrogenation patterns](graphical-abstract.png)

## Scientific focus

The study uses molecular dynamics to examine how geometry, hydrogen coverage, and the spatial distribution of hydrogen change the tensile response of graphene helicoids. The published results report that random hydrogenation initially reduces Young’s modulus, that ultimate strain remains sensitive as coverage increases, and that inner-, outer-, and both-surface patterns produce strongly distribution-dependent behavior. Geometry and temperature provide additional control over stiffness, strain range, and toughness.

This repository keeps the simulation cases close to their original scientific organization while giving generic files clear, conventional names and preserving the identifiers that encode case provenance.

## Repository map

```text
.
├── graphical-abstract.png
├── simulation-data/
│   ├── coverage-{0,30,50,80,100}pct/  # coverage/geometry series
│   ├── inner-surface/                   # inner-face hydrogenation
│   ├── outer-surface/                   # outer-face hydrogenation
│   ├── both-surfaces/                   # both-face hydrogenation
│   ├── double-layer/                    # double-helicoid cases
│   ├── triple-layer/                    # triple-helicoid cases
│   ├── coverage-80pct-reaxff/           # reactive-potential case
│   ├── structures/                      # structural and rendered assets
│   └── x30-d-1/                         # distinct archived case package
├── docs/
│   ├── CASE_GUIDE.md
│   ├── DATA_DICTIONARY.md
│   └── NAMING.md
├── CITATION.cff
└── checksums.sha256
```

See [the case guide](docs/CASE_GUIDE.md) for the scientific grouping and [the data dictionary](docs/DATA_DICTIONARY.md) for file and column definitions.

## Reproducing a case

Git LFS is required for trajectory and restart artifacts.

```bash
git clone https://github.com/Ali-SHN/graphene-helicoid-hydrogenation-mechanics.git
cd graphene-helicoid-hydrogenation-mechanics
git lfs pull
cd simulation-data/coverage-30pct/x30-1-1
lmp -in in.lammps
```

Each executable case is self-contained: `in.lammps` reads the neighboring `structure.data` and local potential file. Where present, `submit.job` preserves an HPC submission example; scheduler directives and launcher paths are cluster-specific and should be adapted locally.

Most input decks use the AIREBO potential with LAMMPS `metal` units. The reactive case under `coverage-80pct-reaxff/` uses charge-bearing atoms, `real` units, and the supplied Reax force field. These inputs were recorded with LAMMPS dated 16 March 2018, so exact reruns should use a compatible build and installed packages.

## Typical case workflow

```mermaid
flowchart LR
    A[structure.data] --> B[Energy minimization]
    P[Local potential] --> B
    B --> C[NPT relaxation at 1 K]
    C --> D[Axial deformation under NVT]
    D --> E[strain-stress.txt]
    D --> F[mechanical-response.data]
    D --> G[Trajectories and restart states]
```

The input decks define the actual run parameters and remain the authoritative record. In particular, they encode the boundary conditions, interaction model, relaxation schedule, deformation rate, output cadence, and stress normalization used for each case.

## Integrity verification

`checksums.sha256` records SHA-256 digests for the research artifacts. After `git lfs pull`, verify them with:

```bash
sha256sum -c checksums.sha256
```

On PowerShell:

```powershell
$valid = $true
Get-Content checksums.sha256 | ForEach-Object {
    $expected, $path = $_ -split '  ', 2
    $actual = (Get-FileHash -LiteralPath $path -Algorithm SHA256).Hash.ToLowerInvariant()
    if ($actual -ne $expected) { Write-Error "Checksum mismatch: $path"; $valid = $false }
}
if (-not $valid) { exit 1 }
```

## Citation

GitHub’s **Cite this repository** control is enabled by [`CITATION.cff`](CITATION.cff). A BibTeX record is also available in [the citation guide](docs/CITATION.md).

## Related publication

- [Publisher page](https://pubs.rsc.org/en/content/articlelanding/2019/cp/c9cp01361j)
- [DOI record](https://doi.org/10.1039/C9CP01361J)
