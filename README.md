# Astropy Astronomy Tools

A standalone Kimi skill-only plugin for FITS data, celestial coordinates, units and quantities, time systems, WCS, tables, cosmology, and related astronomy workflows.

## Contents

- `skills/astropy/SKILL.md`: task routing, local-first workflows, scientific validation, and explicit network/IERS policy.
- `skills/astropy/references/`: units, coordinates, cosmology, FITS, tables, time, WCS, additional modules, and review evidence.
- `LICENSE`: the complete K-Dense MIT license for the ported skill content.
- `ATTRIBUTION.md`: exact source commit and the separate Astropy BSD-3-Clause license notice.

## Dependencies

- Python 3.11 or newer.
- The reviewed workflows target Astropy 8.0.1 and NumPy 2 or newer.
- Astropy's documented runtime dependencies include PyERFA, astropy-iers-data, PyYAML, and packaging.
- SciPy is needed for cosmology, catalog matching, and fitting examples. Plotting, HDF5, pandas, Dask, and other format or visualization integrations are optional.

The plugin never installs packages or updates data automatically. Provision dependencies manually in an isolated project environment and review a fully pinned lockfile for reproducible work.

## Install the skill

Copy only the `skills/astropy/` directory into one of these locations:

- Kimi Code user skills: `~/.kimi-code/skills/astropy/` under `~/.kimi-code/skills/`.
- Portable user skills: `~/.agents/skills/astropy/` under `~/.agents/skills/`.
- Project skills: `.kimi-code/skills/astropy/` or `.agents/skills/astropy/` in the project.

After installation, ask Kimi to analyze astronomical data in natural language, or invoke the skill explicitly with `/skill:astropy`.

There are no bundled executable helpers. Load reference files relative to `skills/astropy/SKILL.md`; no `${KIMI_SKILL_DIR}` setup is needed for the references.

## Network and IERS boundaries

Local FITS, table, unit, coordinate, and WCS operations are the default. Object-name resolution, observatory/site registry lookups, address geocoding, remote FITS reads, general downloads, and IERS updates are optional and require explicit user approval. They may disclose target names, addresses, URLs, credentials, or proprietary locations and may update local caches.

For offline or privacy-sensitive work, set `astropy.utils.iers.conf.auto_download = False` before time or coordinate transforms, check the bundled `astropy-iers-data` coverage, and handle degraded-accuracy warnings explicitly. Record IERS and ephemeris versions whenever precision matters.

See `ATTRIBUTION.md` for K-Dense and Astropy licensing distinctions.
