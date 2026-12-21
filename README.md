# reo-backend

Static backend for [ReoLauncher](https://github.com/drako1k/ReoLauncher) — plain
files served through GitHub Pages. No server code.

## Layout

- `meta/<loader>/v<N>/manifest.json` + `versions/**.json` — modloader catalogs
  and install profiles in the normalized format the launcher parses.
  fabric/quilt are generated from the official loader APIs; forge/neo/ornithe
  are transformed from upstream metadata with library urls rewritten to
  official maven repositories.
- `data/reolauncher/` — launcher data: legal docs (tos.json), version catalog,
  artwork index, modpack bundle catalogs.

## Regenerating

The generators live in the launcher repo under `backend/tools/` — see
`backend/README.md` there for the full documentation. Rerun them and copy the
output here to update loader catalogs.

## binpatch extracts

Modern forge/neoforge installs need pre-extracted installer patch files
(`org.polyfrost.meta:*-installer-extracts`). These are still fetched from the
upstream maven mirror for now; everything else is served from this repo or
official maven repositories.
