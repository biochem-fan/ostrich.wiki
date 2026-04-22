## Introduction

In this tutorial you will process a lysozyme dataset collected at 7 keV.
The hit images preprocessed by OSTRICH are available at CXIDB \#XXX (**TODO**).

If you are not familiar with CrystFEL, we recommend that you read the [CrystFEL tutorial](http://www.desy.de/~twhite/crystfel/tutorial.html).
In this tutorial, we focus on SACLA-specific issues and omit a general SFX introduction.

## Online and offline pipelines

As described in [Nakane et al, J. Appl. Cryst., 2016](http://scripts.iucr.org/cgi-bin/paper?zw5001), the data processing pipeline consists of online (real-time) analysis and offline analysis.

The online analysis monitors the hit rate and detector saturation in real time.
This is discussed in [[Online (realtime) analysis]].
The offline pipeline loads recorded images through the SACLA APIs, performs spot finding and converts hit images into [the NeXus/NXmx format](https://manual.nexusformat.org/classes/applications/NXmx.html).
The outputs can be processed by many programs, including [CrystFEL](https://www.desy.de/~twhite/crystfel/) and [DIALS](https://dials.github.io/).
On this page, we run the offline pipeline.
On the next page, [[Running CrystFEL]], we run CrystFEL and solve the structure.

The pipeline must be run on the SACLA HPC system.
Once hit images have been extracted, you can download them for local processing and backup.
If you do not yet have a SACLA HPC account or simply want to learn how to process the outputs from the pipeline, skip this page and read [[Running CrystFEL]].

## Differences from the Cheetah-based pipeline

If you have never used our previous Cheetah-based pipeline, you can skip this section.

OSTRICH (On-Site Tool for Rapid Image Conversion and Hitfinding) is a next generation data processing pipeline for SACLA.
It uses the same sets of SACLA API to retrieve images and metadata, but employs DIALS, instead of Cheetah, for hit finding.
The hit images are written according to [the NeXus/NXmx standard](https://manual.nexusformat.org/classes/applications/NXmx.html), so that no special code (e.g., a custom dxtbx class) is necessary for downstream processing.

## Data collection

At SACLA, raw images are grouped into runs.
Each run is identified by a run number, while each image is identified by a tag number.
Typically, a run consists of 5,000 exposed images.

Multiple runs are collected while the sample in the injector lasts.
This differs from standard practice at LCLS, where users tend to collect a single long run with tens of thousands of images from a sample batch.

**MPCCD requires additional dark images at the beginning of every run.**
The dark images are used to estimate and subtract the dark-current of the detector.

```
Run 1:  D1 D2 D3 ... D150 E1 E2 E3 ...................... E5000
Run 2:  D1 D2 D3 ... D150 E1 E2 E3 ...................... E5000
Run 3:  D1 D2 D3 ... D150 E1 E2 E3 ...................... E5000
...
(D: dark image, E: exposed image)
```

You can change the number of dark and exposed images in a run using the "Run control GUI".
However, we recommend that you stick to the default.
Because images become available for processing only after the run completes, larger runs increase data processing latency.
MPCCD requires at least 50 dark images per run to obtain a reliable estimate of the dark current.

**CITIUS, on the other hand, does not require dark images for user runs.**
Dark calibration is done by the beamline engineers;
Dark images are ignored for user runs.

## Log in to the SACLA HPC

First, establish a VPN connection to SACLA.
Then log in (`ssh`) to the `xhpcfep` node (`fep` stands for front end processor).
If you are on site, you can use `xhpcfep-bl2` (or `xhpcfep-bl3` for beamline BL3), which is dedicated to the beamline users.

```sh
ssh -Y yourname@xhpcfep # VPN
ssh -Y yourname@xhpcfep-bl2.hpc.spring8.or.jp # on site
```

Once connected, you have to set up public-key authentication.
Please run `ssh xfer1`.
If this does not ask you a password, you are ready; please skip to the next section.
Otherwise, run the following.

```sh
mkdir -p ~/.ssh
ssh-keygen -t ed25519 # create a key pair
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys # add this to the allowed key list
```

Please run `ssh xfer1` again and verify it no longer prompts for a password.

## Start the pipeline

Next, create and change to your working directory.

```sh
mkdir /work/yourname/cheetah-test
cd /work/yourname/cheetah-test
```

**WARNING!**
Files under `/work` are automatically deleted 90 days after last access.
The quota is 5 TB.
After your experiment, move files to `/UserData/yourname`, which has a larger quota (100 TB).
Files there are automatically removed 3 years after creation (not last access!).
`/home` does not have time limits but the quota is smaller (100 GB).
This is where you install your scripts and programs.
Please consult the SACLA data retention policy for the latest information as the quota and time limits may change from time to time.

You are now ready to launch the OSTRICH GUI.

```sh
source ~sacla_sfx_app/setup.sh
ostrich-dispatcher &
```

If you have a priority queue approved for your beamtime, you can specify it with `--queue=bl2-occupancy`, where `bl2-occupancy` is the name of the queue provided by the HPC administrators.

By default, beamline 2 is selected, since most SFX experiments are performed there.
If your data were collected in the beamline 3, make sure you choose `BL3` in the GUI.
You can also add `--bl=3` to the command line to make it the default.

## Submit jobs

Type `282019-282034` into the `Run ID` text box, choose `BL2` and click the `Submit` button.
During your beamtime, you have to specify your own run number, of course.

You can omit the second number;
OSTRICH will then automatically detect and submit all runs after the first.
(e.g. `282019-`; but do **NOT** do it now. It will submit thousands of runs from 282019 to the latest runs!)
Do not forget to stop OSTRICH when your beamtime finishes.
Otherwise OSTRICH keeps processing the following user's runs.

## Monitor the progress

You can select multiple rows by holding the Ctrl key while clicking (as in Explorer or Finder).
After selection, a right-click shows a menu.
`Count sums` shows a summary.

```
Type: normal
Total: 77133
Processed: 77133
Accepted: 77133
Hits: 13322 (17.3% of accepted)
Indexed: 12050  (90.5% of hits)
```

One job usually takes 5 to 10 minutes to complete.
If it takes significantly longer, your runs might have been migrated to the tape archive.
This (automatically and transparently) happens several weeks after data collection.

## View diffraction images

Select a *single* row and choose `View hits in hdfsee` in the right-click menu to launch the `hdfsee` viewer in CrystFEL with several extensions.

If indexing has been started, the stream file is loaded.
Otherwise, only the image file is loaded.
With the stream file, a table is displayed.
Here, you can sort images by resolution or number of spots.
By clicking a row, the selected image can be displayed.

<img width="800" height="522" alt="hdfsee" src="https://github.com/user-attachments/assets/8f4a439d-d3e1-4710-b43c-847f1b96aff9" />

Key bindings are as follows:

* F3 or `[View]-[Set binning]`  
  Change binning. 2 by default. 1 shows the image in the original size  
* F5 or `[View]-[Boost intensity]`  
  Bigger numbers will darken the image  
* F8 or `[View]-[Features]`  
  Mark detected spots by black circles, predicted (integrated) spots by red circles  
* F9 or `[View]-[Resolution Rings]`  
  Show resolution rings

Because the diffraction geometry has not been optimized yet, the spots tend to be over-predicted to compensate for positional errors.

Note that even when multiple rows are selected, you can examine images and cell parameters of a single run alone.

Select a *single* row and choose `View hits in DIALS` in the right-click menu to launch `dials.image_viewer`.
This is useful when creating masks but otherwise not recommended because it is very slow over X forwarding.

## Examine the output

In your working directory, you will find the following files and directories:

* 282019-0/  
  * 282019.geom (CrystFEL geometry)  
  * run266702-0.h5 (hit images)  
  * 282019-0.stream (CrystFEL result stream)  
  * ... (other log files)  
* 282019-1/  
  * run282019-1.h5  
  * ...  
* 282019-2/  
  * run282019-2.h5  
  * ...  
* 282020-0/  
  * 282020.geom  
  * run282020-0.h5  
  * ...  
* 282020-1/  
  * run282020-1.h5  
  * ...  
* 282020-2/  
  * run282020-2.h5  
  * ...  
* 282021-0/...  
* 282021-1/...  
* 282021-2/...  
* ...

All hit images in a processing batch are packed into a single HDF5 file (`runXXXXXX-Y.h5`) to reduce filesystem overhead.

The images have had (1) dark current subtracted and (2) detector gains normalized.
Normalization means that 1 photon corresponds to 8 counts (10 for MPCCD);
in other words, the detector gain is 8 (10 for MPCCD) by definition.

Although geometry files are generated in each folder, they are identical;
you can use any of them. The detector geometry is constant during your beamtime.