# Naming conventions

Generic filenames were normalized to make the repository easier to navigate and execute. Scientific case identifiers were retained so that directory provenance remains intact.

## Normalized files

| Current name | Purpose |
|---|---|
| `in.lammps` | LAMMPS input deck |
| `structure.data` | LAMMPS-format atomic structure |
| `CH.airebo` | Local AIREBO parameter file |
| `submit.job` | HPC submission example |
| `strain-stress.txt` | Compact mechanical response |
| `mechanical-response.data` | Full averaged response table |
| `relaxation.lammpstrj` | Relaxation trajectory |
| `stress-N.lammpstrj` | Atomic stress snapshot |
| `fields-N.lammpstrj` | Averaged atomic fields |
| `trajectory-N.lammpstrj` | Deformation trajectory |
| `scheduler-output.log` | Scheduler standard output |
| `thermodynamic-history.log` | Additional historical LAMMPS log |
| `visualization-structure.pdb` | PDB model prepared for visualization |
| `pristine-scene.dat`, `outer-30pct-scene.dat` | VMD/Tachyon scene descriptions |
| `pristine-render.bmp`, `outer-30pct-render.bmp` | Rendered scene images |

All active `read_data`, potential, output, loop-jump, and scheduler-script references were updated together with these names.

## Directory conventions

- Coverage directories use `coverage-Npct` so their names work consistently in shells and URLs.
- Distribution cases use `inner-surface`, `outer-surface`, and `both-surfaces`.
- Multi-helicoid cases use `double-layer` and `triple-layer`.
- The reactive variant is explicit in `coverage-80pct-reaxff`.
- Original case identifiers such as `x30-1-1`, `x30-1in-1`, and `x30-d-1` are intentionally unchanged.

Opaque structural asset names and restart indices are also preserved where their exact semantic expansion cannot be established from the file itself. This avoids introducing speculative scientific labels.
