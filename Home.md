# Serial femtosecond crystallography at SACLA

This wiki provides information about serial femtosecond crystallography (SFX) experiments at SACLA.

Please note that this is **unofficial** documentation.
The author is a power user of SACLA, but *not* a member of the facility.
The information provided here does not represent the official view of SACLA.
I hope this wiki and my software are useful to SFX users but I make no warranties regarding its usefulness or correctness.
Please use them at your own risk.

For questions and bug reports, please contact me by email or via the repository's "Issues" page.

Although not legally required, as a good academic practice, please please do the followings:

- When you publish your results, please cite relevant papers:
  Real time monitoring and hit finding were performed by OSTRICH (On-Site Tool for Rapid Image Conversion and Hitfinding), a new version of SACLA data processing pipeline [DOI: 10.1107/S1600576716005720] based on DIALS [DOI: 10.1107/S2059798317017235].
- Please help method development by depositing raw diffraction patterns to [CXIDB](https://www.cxidb.org/index.html).

As of April 2026, this tutorial and the pipeline use CrystFEL 0.12.0.

NOTE: The older tutorial for the Cheeta-based pipeline is available at https://github.com/biochem-fan/cheetah/wiki. 

## References

We recommend all users to read the following resources.

* [CrystFEL website](http://www.desy.de/~twhite/crystfel/) — especially [tutorials](https://www.desy.de/~twhite/crystfel/tutorial.html) and [best practice guides](https://www.desy.de/~twhite/crystfel/bestpractice.html).
* [Data processing pipeline for serial femtosecond crystallography at SACLA](http://scripts.iucr.org/cgi-bin/paper?zw5001)  
  Nakane et al. *J. Appl. Crystallogr.* 49.3 (2016), open access

## Contents

Many pages are not ready yet.
[The old wiki for the Cheetah-based pipeline](https://github.com/biochem-fan/cheetah/wiki) has more pages, but information there might be outdated.

* Basics
   * [[Running the pipeline]]
   * [[Running CrystFEL]]
   * [[Optimizing the results]]
   * SACLA HPC system — Please look at the official manual
   * [[Online (realtime) analysis]]
   * [[Working with MPCCD images]]
   * [[Working with CITIUS images]]

* Advanced topics
   * [Time-resolved experiments (without the timing tool)](https://github.com/biochem-fan/cheetah/wiki/Time-resolved-experiments-%28without-timing-tool%29) — the content of the Cheetah tutorial remains valid
   * [Time-resolved experiments (with the timing tool)](https://github.com/biochem-fan/cheetah/wiki/Time-resolved-experiments-%28with-timing-tool%29) — the content of the Cheetah tutorial remains valid
   * [[Dealing with unusual geometries and masks]]
   * [[Processing images by DIALS]]