# PixInsight XISF masters: astrometric solution and pixel data

Observed on masters from PixInsight WBPP and ImageSolver, read from Python on Windows 11.

## Solution stored as XISF properties

- WBPP and ImageSolver store a master's astrometric solution as XISF properties, not FITS keywords: `PCL:AstrometricSolution:ReferenceCelestialCoordinates` (F64Vector RA, Dec in degrees), `ReferenceImageCoordinates` (x, y with y counted from the top), `LinearTransformationMatrix` (F64Matrix 2x2, degrees per pixel), `ProjectionSystem` (Gnomonic), plus spline distortion tables.
- Values are base64 `inline:base64` little-endian doubles in the XML header. The header sits at the start of the file: 8-byte `XISF0100`, 4-byte length, 4 reserved bytes, then the XML (10-220 KB).
- Some masters also carry `CRVAL`/`CD` FITS keywords. Masters made by drizzle channel splits (single-channel B/G/R `.xisf`) can have neither.
- The properties give only the linear part: about 15 px off at the edges of a 10 degree field on a 135 mm lens.

## Pixel data

- Uncompressed planar Float32 XISF: `location="attachment:<offset>:<size>"` gives the byte range, shape (channels, height, width), rows top-first.

## Matching a processed jpg to its master

- A processed jpg can be the master rotated 90 degrees (an "autocrop" master of 6185x4014 became a 4014x6185 jpg). Which of the 8 turns/flips applies can be found by correlating high-pass (star-only) previews: 0.77 for the right one against about 0 for the others. Low-pass brightness correlation does not discriminate.
