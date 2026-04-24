# Working with CITIUS Images

CITIUS is a new generation of X-ray detectors at SACLA, succeeding MPCCDs.
It consists of 8 sensor panels (CITIUS 2.2M) or 72 sensor panels (CITIUS 20.2M).
All eight panels in a CITIUS 2.2M lie on a plane.
72 panels in a CITIUS 20.2M are arranged in 12 rows x 6 terraced columns.
The central two columns are furthest from the sample, followed by the two franking columns.
The outer two columns are closest to the sample.

## Saturation

When a pixel in CITIUS saturates, some intensities are lost.
When many photons hit a small area on the detector, generated electrons repell each other and the PSF (point spread function) increases for the spot.
This behaviour is different from that of [MPCCDs](Working-with-MPCCD-images#saturation).

**Warning: too strong beams irreversibly damage the detector!**
At the same time, you cannot bring out full diffraction potential of your crystals with too much attenuation.
This is a trade-off.
You should discuss this issue with your beamline scientists (the author of this document does not represent the SACLA facility).

## Mask

Unlike [MPCCD](Working-with-MPCCD-images#detector-versions), there are no shadows from amplifier shields or vacuum flanges.

OSTRICH retrieves bad/unreliable pixel coordinates from the facility API and write a pixel mask in the NeXus/NXmx output file.
Both DIALS and CrystFEL respect this pixel mask.