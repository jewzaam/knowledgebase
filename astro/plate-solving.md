# Plate solving processed images (ASTAP, astrometry.net, tetra3rs)

Observed on Windows 11 while solving stretched and linear astrophotography images for a personal image-search project. Versions: ASTAP command-line `astap_cli` v2026.11, astrometry.net 0.97, tetra3rs 0.14.

## ASTAP command line

- Flags: `-f` image (fits/tiff/png/jpg), `-ra` hours, `-spd` (dec + 90), `-fov` image HEIGHT in degrees, `-r` search radius, `-z 0`, `-s` max stars, `-D` database, `-d` database folder, `-wcs`, `-o` output basename. The result lands in `<basename>.wcs` and `<basename>.ini`.
- The `.wcs` file is one line of 80-character FITS cards with no newlines. Parse it in 80-character chunks, not by line.
- With no `-D`, ASTAP picks D80 up to about 6 degree fields and G05 above. It prints "Large FOV, use G05 database" above about 6.4 degrees, yet on a 6.4 degree linear master D80 solved and G05 failed.
- The field-height hint is touchy: one image solved at 0.98x and 1.02x of the right value and failed at 0.94x. Sweep a few hints. On a clean image the tolerance is about +-12% of scale (an IC443 crop with a true 0.81 degree field solved at 0.75, 0.81 and 0.9 degree hints).
- ASTAP matches quads using star brightness. It fails on stretched, colour-processed or star-reduced jpgs even with exact centre, scale and a 1 degree radius, while linear data (a PixInsight master converted to a mono FITS) solves in about 1 s. Position-only solvers (astrometry.net, tetra3rs) solve the same stretched jpgs.
- Database installers (`d80_star_database.exe`, `g05_...`, `d20_...`) are unsigned Inno Setup packages. They run silently with `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- /DIR=<folder>`, and several databases can share one folder. Download from `downloads.sourceforge.net/project/astap-program/star_databases/<name>.exe`; the `.zip` variants return an HTML interstitial or 404 from a script.
- Sizes: D80 about 1.25 GB, D20 about 0.4 GB, G05 about 0.1 GB. Auto-selection never picks D20 while D80 is installed.

## astrometry.net on Windows

- There is no native Windows build, and the PyPI `astrometry` package does not support Windows. It builds from the 0.97 release tarball under a per-user Cygwin (`setup-x86_64.exe --no-admin`; packages `gcc-core make pkg-config libcairo-devel libpng-devel libjpeg-devel zlib-devel netpbm libnetpbm-devel libcfitsio-devel swig python3`), then `make` and `make install INSTALL_DIR=...`. This takes about 10 minutes and exits 0 with no patches. JPEG input needs netpbm (`jpegtopnm`).
- Cygwin Python has no astropy or fitsio, so `solve-field` fails in its Python helpers `removelines` and `uniformize` ("NoPyfits has no attribute open"). Run it with `--no-remove-lines --uniformize 0`.
- Useful flags: `--scale-units degwidth --scale-low/--scale-high`, `--ra --dec --radius`, `--downsample N`, `--cpulimit`, `--no-plots`. The output is `in.wcs`. Hinted solves took 15-50 s; a fully blind solve of a 1900 px crop took 28 s.
- Index files: the 4100 series (Tycho-2, scales 7-19, about 0.55 GB in total, for fields over 1 degree) from `data.astrometry.net/4100/`; the 5200 LITE series (Tycho-2 + Gaia DR2, scales 0-6) from `portal.nersc.gov/project/cosmo/temp/dstn/index-5200/LITE/` as 48 HEALPix tiles per scale (scale 3: 2.3 GB, 4: 1.1 GB, 5: 0.6 GB, 6: 0.3 GB, all tiles). Scale 0 alone is 14 GB.
- The WCS counts image rows from the TOP of a jpg; ASTAP and FITS count from the bottom. Before using it with a bottom-up convention flip pixel y: `CRPIX2 = height + 1 - CRPIX2`, and negate `CD1_2` and `CD2_2`. This agreed within 3-7 px with a master-derived solution on a 6185 px tall image.
- Launching Cygwin tools from Windows: put the work in a script file and pass arguments to it (`bash.exe -l /home/user/script.sh arg1 ...`) from a real process-spawn API. Building the command line as a PowerShell `Start-Process -ArgumentList` string breaks on spaces, quotes and `&`. Windows paths appear under `/cygdrive/c/...`.

## tetra3rs

- `pip tetra3rs` 0.14 is a Rust star-pattern solver with a Windows wheel. It uses star positions only. The bundled Gaia catalog is complete to about magnitude 10 (about 20 stars per square degree), so fields under about 0.9 degrees fail and 1-2 degree fields solve only sometimes.
- `SolverDatabase.generate_from_gaia(max_fov_deg, min_fov_deg)` took 20 s for 5-15 degrees and 6 minutes for 1-6 degrees.
- On a stretched 6.6 degree jpg it solved with `sigma_threshold=15` and the 80 brightest centroids, `pattern_checking_stars=30`, `match_threshold=1e-3`; lower thresholds with hundreds of centroids did not. The error keyword is `fov_max_error_deg`.
- `SolveResult.world_to_pixel` returns offsets from the image CENTRE (+x right, +y down).

## Scale hints for processed jpgs

- A jpg's field is not always the rig's frame. Pixel width x native scale gives the field of a crop at native sampling; a drizzled jpg has half-size pixels (divide), a binned one double; a preview may be the whole frame shrunk.
- Giving a solver only the whole-frame hypothesis rejected crops (a 1900 px crop covering 0.9 degrees was hinted as 3 degrees). Try each hypothesis.
