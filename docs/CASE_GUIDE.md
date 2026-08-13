# Case guide

The directory names expose the principal variables studied in the publication: hydrogen coverage, hydrogen placement, and helicoid geometry. The input file inside each executable case is the authoritative specification.

## Case families

| Directory | Scientific role | Potential style |
|---|---|---|
| `coverage-0pct/` | Pristine reference geometries | AIREBO |
| `coverage-30pct/` | 30% hydrogen-coverage geometry series | AIREBO |
| `coverage-50pct/` | 50% hydrogen-coverage geometry series | AIREBO |
| `coverage-80pct/` | 80% hydrogen-coverage geometry series | AIREBO |
| `coverage-100pct/` | Fully hydrogenated geometry series | AIREBO |
| `inner-surface/` | Hydrogen assigned to the inner surface | AIREBO |
| `outer-surface/` | Hydrogen assigned to the outer surface | AIREBO |
| `both-surfaces/` | Hydrogen assigned across both surfaces | AIREBO |
| `double-layer/` | Double-helicoid configurations | AIREBO |
| `triple-layer/` | Triple-helicoid configurations | AIREBO |
| `coverage-80pct-reaxff/` | Reactive-potential comparison at 80% | Reax |
| `structures/` | Atomic models and visualization assets | — |
| `x30-d-1/` | A distinct archived case retained separately from the similarly labeled double-layer case | AIREBO |

The `x30-d-1/` package is intentionally not merged with `double-layer/x30-d-1/`: their atomic structure files are different.

## Geometry identifiers

For the regular coverage series, the middle identifier selects a geometry. The following parameters are read directly from the corresponding pristine input decks.

| Identifier | `s` | `n77` | `n75` | `RP` | `dx` |
|---|---:|---:|---:|---:|---:|
| `1` | 2 | 0 | 7 | 4 | 0 |
| `2` | 1 | 0 | 4 | 8 | 0 |
| `3` | 4 | 0 | 4 | 8 | 0 |
| `4` | 2 | 0 | 6 | 8 | 0 |
| `5` | 2 | 0 | 2 | 8 | 0 |

These variables feed the geometric expressions for circumference and the small and large diameters in `in.lammps`. They should be interpreted through those expressions rather than as independent measured observables.

## Common AIREBO protocol

The AIREBO decks share the following recorded setup:

- non-periodic boundaries in `x` and `z`, periodic in `y` (`m p m`);
- `metal` units and `atom_style atomic`;
- AIREBO cutoff/control line `pair_style airebo 4.0 1 1`;
- conjugate-gradient minimization request;
- velocities initialized at 1 K with seed `511124`;
- two NPT relaxation stages along `y`, followed by reset of the timestep;
- NVT deformation along `y` at an engineering strain rate parameter of `4.60e-4` per LAMMPS time unit;
- per-atom stress, potential energy, radial coordinate, aggregate response, trajectory, and restart output.

The decks set `run1 = 300000` and `repeat = 350`. Check the input and local resource requirements before launching the complete loop.

## Reactive-potential case

`coverage-80pct-reaxff/x80-1-1/` uses `units real`, `atom_style charge`, the supplied `ffield.reax.cho`, and the historical `pair_style reax` syntax. It is therefore not interchangeable with the AIREBO cases without deliberate unit, package, and syntax review.

## Reading a case directory

| Name | Role |
|---|---|
| `in.lammps` | Executable simulation input |
| `structure.data` | LAMMPS atomic data file |
| `CH.airebo` or `ffield.reax.cho` | Local interaction model |
| `submit.job` | Cluster submission example |
| `log.lammps` | Preserved LAMMPS execution log |
| `mechanical-response.data` | Time-averaged response table |
| `strain-stress.txt` | Compact strain/stress record |
| `relaxation.lammpstrj` | Relaxation trajectory |
| `stress-*.lammpstrj` | Atomic stress snapshots |
| `fields-*.lammpstrj` | Averaged atom-field snapshots |
| `trajectory-*.lammpstrj` | Deformation trajectories |
| `ali*.restart`, `ali1*.restart` | Alternating LAMMPS restart states |
