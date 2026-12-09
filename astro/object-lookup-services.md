# Object lookup services (SIMBAD, CDS Sesame, AstroBin)

Observed from scripts on Windows 11 in December 2026.

## SIMBAD and CDS

- The CDS main page `https://simbad.cds.unistra.fr/simbad/` returned 404. The CfA mirror `https://simbad.cfa.harvard.edu/simbad/` works, including `sim-id?Ident=NAME` and `sim-coo?Coord=RA+DEC&Radius=10&Radius.unit=arcmin`.
- CDS Sesame (`https://cds.unistra.fr/cgi-bin/nph-sesame/-oI/SNV?name`, follow the 302) returns `%J` RA and Dec in degrees and `%I.0` the main identifier.
- SIMBAD TAP (`https://simbad.cfa.harvard.edu/simbad/sim-tap/sync`, `FORMAT=tsv`): ADQL `LIKE` is case sensitive, and `UPPER()` and `ILIKE` are not supported. Identifiers are cased per catalogue (`HH`, `SH 2-199`, `vdB`) and padded with spaces (`NGC  1976`).
- `basic.galdim_majaxis` / `galdim_minaxis` (arcmin) and `galdim_angle` are the object sizes. Many objects (Wolf-Rayet stars, Sh2-122) have none.

## AstroBin

- The public API is closed: AstroBin staff stated on 2026-02-07 that it is intentionally closed and no new keys are issued.
- astrobin.com blocks headless Chrome with a Cloudflare challenge.
