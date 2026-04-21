## Introduction

Here you will process a lysozyme dataset collected at 7 keV.
The hit images pre-processed by OSTRICH are available at CXIDB \#XXX (**TODO**).

If you are not familiar with CrystFEL, we recommend that you go through the [CrystFEL tutorial](http://www.desy.de/~twhite/crystfel/tutorial.html).
In this tutorial, we focus on SACLA specific issues and skip general SFX introduction.

## Online and offline pipeline

As described in [Nakane et al, J. Appl. Cryst., 2016](http://scripts.iucr.org/cgi-bin/paper?zw5001), the data processing pipeline consists of the online (realtime) analysis and the offline analysis.

The online analysis monitors the hit rate and detector saturation in realtime.
This is discussed in [[Online (realtime) analysis]].
The offline pipeline loads recorded images through SACLA API, runs spot finding and converts hit images into [the NeXus/NXmx format](https://manual.nexusformat.org/classes/applications/NXmx.html).
The outputs can be processed by many programs, including [CrystFEL](https://www.desy.de/~twhite/crystfel/) and [DIALS](https://dials.github.io/).
In this page, we run the offline pipeline.
In the next page, [[Running CrystFEL]], we run CrystFEL and solve the structure.

The pipeline must be run on the SACLA HPC system.
Once hit images have been extracted, you can download them to process them locally.
If you do not have a SACLA HPC account yet, or just want to learn how to process the outputs from the pipeline, skip this page and read [[Running CrystFEL]].

## Difference from Cheetah-based pipeline

If you have never used our old Cheetah-based pipeline, you can skip this paragraph.

OSTRICH, On-Site Tool for Rapid Image Conversion and Hitfinding, is a new generation of the data processing pipeline for SACLA.
It uses the same sets of SACLA API to retrieve images and metadata but employs DIALS, instead of Cheetah, for hit-finding.
The hit images are written according to [the NeXus/NXmx standard](https://manual.nexusformat.org/classes/applications/NXmx.html), so that no special codes (e.g. a custom dxtbx class) are necessary for data processing.

## Data collection

At SACLA, raw images are grouped into runs.
A run is identified by a run number, while an image is identified by a tag number.
Typically, a run consists of 5,000 exposed images.

Multiple runs are collected as long as the sample in the injector lasts. This is different from the standard practice at LCLS, where people tend to collect a long run with tens of thousands of images from a sample batch.

**MPCCD needs additional dark images at the beginning of every run.**
The dark images are used to estimate and subtract the dark-current of the detector.

```
Run 1:  D1 D2 D3 ... D150 E1 E2 E3 ...................... E5000
Run 2:  D1 D2 D3 ... D150 E1 E2 E3 ...................... E5000
Run 3:  D1 D2 D3 ... D150 E1 E2 E3 ...................... E5000
...
(D: dark image, E: exposed image)
```

You can change the number of dark and exposed images in a run by the "Run control GUI".
However, we recommend you to stick to the default.
Since images become available for processing only after the run has been completed, a bigger run means an increased latency of data processing.
MPCCD needs at least 50 dark images in each run to get a reliable estimate of the dark current.

**CITIUS, on the other hand, does not require dark images on user runs.**
Dark calibration is done by the beam line engineers.
Dark images are simply ignored.

## Log in to the SACLA HPC

First, establish a VPN connection to SACLA.
Then log in (`ssh`) to the `xhpcfep` node (fep stands for front end processor).
If you are on site, you can use `xhpcfep-bl2` (or `xhpcfep-bl3` for beamline BL3), which is dedicated to the beam line user.

```sh
ssh -Y yourname@xhpcfep # VPN
ssh -Y yourname@xhpcfep-bl2.hpc.spring8.or.jp # on site
```

Once connected, you have to set up public key authentication.
Please run ``ssh xfer1`.
If this does not ask you a password, you are ready; please skip to the next section.
Otherwise, run the following.

```sh
mkdir -p ~/.ssh
ssh-keygen -t ed25519 # create a key pair
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys # add this to the allowed list
```

Please run `ssh xfer1` again and make sure it no longer asks you for a password.

## Start the pipeline

Next, create and go to your work directory.

```sh
mkdir /work/yourname/cheetah-test
cd /work/yourname/cheetah-test
```

**WARNING!**
Files under `/work` are automatically deleted 90 days after final access.
The quota is 5 TB.
After your experiment, move files to `/UserData/yourname`, which has a larger quota of 100 TB.
Files there are automatically removed 3 years after creation (not final access!).
`/home` doesn't have time limits but the quota is smaller at 100 GB.
This is where you install your scripts and programs.
Please consult the SACLA data retention policy for the latest information because the quota and time limits change from time to time.

Now you are ready to launch the OSTRICH GUI.

```sh
source ~sacla_sfx_app/setup.sh
ostrich-dispatcher &
```

If you have a priority queue approved for your beamtime, you can specify it as `--queue=bl2-occupancy`, where `bl2-occupancy` is the name of the queue told by the HPC administrators.

By default, the beamline 2 is selected, since most SFX experiments are performed there.
If your data are collected in the beamline 3, make sure you choose `BL3` in the GUI.
You can also add `--bl=3` to the command line to make it the default.

## Submit jobs

Type `282019-282034` to the `Run ID` text box, choose `BL2` and click the `Submit` button.
During your beamtime, you have to specify your own run number, of course.

You can omit the second number.
Then OSTRICH will automatically detect and submit all runs after the first.
(e.g. `282019-`; but do **NOT** do it now. It will submit more than thousands of runs from 282019 to the latest runs!)

## Monitor the progress

You can select multiple rows by clicking with Ctrl keys (as in Explorer or Finder).
After selection, a right-click shows a menu.
`Count sums` tells you the summary.

```
Type: normal
Total: 77133
Processed: 77133
Accepted: 77133
Hits: 13322 (17.3% of accepted)
Indexed: 12050  (90.5% of hits)
```

One job usually takes 5 to 10 minutes to complete.
If it took significantly longer, your runs might have been transferred to the tape archive.
This (automatically and transparently) happens several weeks after data collection.

## View diffraction images

Selecting *one* row and choosing `View hits in hdfsee` in the right-click menu launches the `hdfsee` viewer in CrystFEL with several extensions.

If indexing has been started, the stream file is loaded.
Otherwise, only the image file is loaded.
With the stream file, a table is displayed.
Here, you can sort images by resolution or number of spots.
By clicking a row, the selected image can be displayed.

Key bindings are as follows:

* F3 or `[View]-[Set binning]`  
  change binning. 2 by default. 1 shows the image in the original size  
* F5 or `[View]-[Boost intensity]`  
  bigger numbers will darken the image  
* F8 or `[View]-[Features]`  
  mark detected spots by black circles, predicted (integrated) spots by red circles  
* F9 or `[View]-[Resolution Rings]`  
  show resolution rings

Because the diffraction geometry has not been optimized yet, the spots tend to be over-predicted to compensate for positional errors.

Note that even when multiple rows are selected, you can examine images and cell parameters of a single run alone.

Selecting *one* row and choosing `View hits in DIALS` in the right-click menu launches `dials.image_viewer`.
This is useful when making masks but otherwise I don’t recommend it.
It is very slow over X forwarding.

## Examine the output

In your work directory, you will find these files and directories:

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

All hit images in a processing batch are packed into a big HDF5 file (`runXXXXXX-Y.h5`) to reduce file system overhead.

The images had (1) dark current subtracted and (2) detector gains normalized. (2) means that 1 photon corresponds to 8 counts (10 for MPCCD). In other words, the detector gain is 8 (10 for MPCCD) by definition.

Although geometry files are generated in each folder, they are all the same; you can use any of them. The detector geometry is constant during your beamtime.