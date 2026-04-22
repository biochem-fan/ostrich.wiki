## Introduction

Now that hit images have been written out in the NXmx format by OSTRICH, we are ready to index and integrate them by CrystFEL.

Why do we run CrystFEL again after the pipeline did so automatically?
It is to find and use better parameters.
Parameters that affects the data quality include:

* unit cell constants (prior cell information for indexing)
* detector distance (also called camera length)  
* beam center  
* spot finding parameters  
* detector metrology (arrangement of sensor panels)

Before data processing, you know only rough estimates of them.
The pipeline processes the dataset with default parameters to give you a bottom line result.
You should optimize the parameters by trial-and-error.
Some of them, such as the detector distance, beam center and detector metrology, are relatively stable during a beam time.
Thus, if you collect a calibration dataset at the beginning of the beam time, you can refine them just once and apply the values to other datasets
In contrast, cell parameters and spot finding parameters should be optimized for every sample.

By default, OSTRICH performs the first round of CrystFEL without providing the known cell parameters.
This is to allow you to detect unexpected changes in the crystal polymorphs and precipitation of small molecule salts.
If CrystFEL is executed with prior cell information, crystals that do not match it are silently rejected and you might miss the presence of them.

We proceed as follows:

1. find the (rough) unit cell parameters
2. optimize the camera length and the beam center
3. optimize spot finding parameters  
4. index all images  
5. refine detector metrology

## Working locally (another choice)

If you do not have a SACLA HPC account, you can download OSTRICH outputs from CXIDB #XXX (**TODO**).
Download several images from the `Raw Files` page and extract the corresponding geometry file in the `Metadata` archive.
Here we will use runs 282019 to 282034.

## Get an interactive job

You are not allowed to run resource intensive programs (`indexamajig`, `process_hkl`, etc) on the login nodes.
If you run `indexamajig` there, your connection will be closed!
You must submit an interactive job to a worker node and work on it.
A worker node has 48 cores and ~ 180 GB RAM but I suggest you use one third of it for an interactive shell.

```
qsub -I -X -l nodes=1:ppn=16 -l mem=60g
```

The `-X` option enables you to use GUI applications (like `cell_explorer`).

## Find the unit cell parameters

Open the OSTRICH GUI and select a few runs.
Selecting `Check cell` in the right-click menu launches `cell_explorer` in the CrystFEL suite and shows the histogram of the unit cell parameters.

**TODO**: Add a screenshot

You can use the mouse wheel to zoom in and out.
You can drag on the histogram to select a subregion of the histogram.
Select the main peaks in the a, b, c, alpha, beta and gamma panels and press `Ctrl-F` (or `[Tools]-[Fit cell]` in the menu) to fit Gaussian distributions.

Histogram bins are sometimes too wide (coarse) and the fit can be inaccurate.
Press `+` once or twice to make bins finer.
If bins become too fine, press `-` to make them coarser.
Adjust bins in each histograms (a, b, c, alpha, beta, gamma) and press `Ctrl-F` again to refresh fitting.

Here we get the putative cell parameters 38.49, 78.96, 80.19, 89.83, 89.81, 89.84 (your values can be slightly different).
These values are not very accurate because the diffraction geometry has not been optimized yet.
Also note that CrystFEL does not apply Bravais lattice constraints and report cells in the primitive setting when no prior cell information is provided.

If you have a CCP4 license, you can use `othercell` by Phil Evans to explore the metric symmetry:

```sh
$ othercell
Type cell >>
38.49 78.96 80.19 89.83 89.81 89.84
Type lattice type >>
P
Type target cell, or eof (control/D) for no target >>
<<<<<<<<<<<
Lattice point group: P 4 2 2
 within angular tolerance    3.0 (reset with eg -tol[erance] 5)

                      Lattice cell:    79.58   79.58   38.49      90.00   90.00   90.00
Lattice unit cell after reindexing:    78.96   80.19   38.49      89.81   89.84   89.83
```

## Optimization of the camera length and the beam center

The camera length (detector distance) is usually 50.0 mm but can be larger to make room for e.g. excitation laser.
You should ask the beam line staff to get the value for your experiment.
Importantly, **the actual distance can vary more than 2 mm from the nominal value**.

If the initial index rate in the OSTRICH GUI is lower than expected and/or the unit cell parameters are different from your expectation, the real distance is probably off.

The camera length is the most unreliable parameter in a SFX experiment, followed by the beam center.
Thus, optimization of them is the first step of every beam time.
For this, you need 300 - 500 indexable images.
Here we use run 282019, which contains 479 hits in three files.

First, make a `clen-test` directory and go there.

```sh
mkdir clen-test
cd clen-test
```

Create a file list for CrystFEL.

```
ls ../282019-?/run*.h5 > 282019.lst
```

Use the following one-liner to create many geometry files by varying camera lengths from 49.0 mm to 52.0 mm by 0.5 mm.

```sh
cp ../282019-0/282019.geom orig.geom # all geometries are the same
for len in `seq 490 5 520`; do sed 's/clen.*/clen = 0.0'$len'/' orig.geom > sacla-26apr-tutorial-$len.geom; done
```

The above command replaces the camera length in the `clen=` line.
Note that the unit is the meter.

Copy a CrystFEL cell file from `~sacla_sfx_app/packages/scripts/sfx.cell` and update cell parameters to those found above.

```
CrystFEL unit cell file version 1.0

lattice_type = tetragonal
centering = P 
unique_axis = c

a = 79.6 A
b = 79.6 A
c = 39.2 A
al = 90.0 deg  
be = 90.0 deg  
ga = 90.0 deg
```

Unlike earlier versions, CrystFEL 0.12 respects the Bravais lattice constraints in indexing and cell refinement.

Submit indexing jobs. Copy `/home/sacla_sfx_app/packages/scripts/index-xg-p8-mille-clen.sh` and update the geometry file name.

```bash
#!/bin/bash 
#PBS -l nodes=1:ppn=16
#PBS -l mem=50g
#PBS -q serial
if [ -n "$PBS_O_WORKDIR" -a "$PBS_ENVIRONMENT" != "PBS_INTERACTIVE" ]; then
        cd $PBS_O_WORKDIR
fi

source ~sacla_sfx_app/setup.sh`  
export PATH=/home/sacla_sfx_app/packages/crystfel-0.12.0/build:$PATH`  
if [ -z "$TARGET" -o -z "$CLEN" ]; then
        echo "please set TARGET and CLEN"
        exit 1
fi
TARGET=${TARGET%.lst}
OUTPUT=xg-$TARGET-$CLEN.stream
OUTPUT_MILLE=xg-$TARGET-$CLEN.bin
rm -f $OUTPUT

indexamajig -i $TARGET.lst -o $OUTPUT -j 16 -g sacla-26apr-tutorial-$CLEN.geom -p ./sfx.cell --indexing=xgandalf --peaks=peakfinder8 --threshold=0 --min-pix-count=2 --local-bg-radius=3 --min-snr=5.0 --int-radius=3,4,7 --mille  --mille-file=$OUTPUT_MILLE
```

and submit jobs:

```bash
for len in `seq 490 5 520`; do qsub -v TARGET=282019.lst,CLEN=$len index-xg-p8-mille-clen.sh; done
```

If you are working not on SACLA HPC, but locally, try the following (much slower):

```bash
for len in `seq 490 5 520`; do TARGET=282019.lst CLEN=$len sh index-xg-p8-mille-clen.sh; done
```

Examine the indexing rate. The `index_rate` command is a bash function defined as follows.

```bash
index_rate() { for f in "$@";  do echo -n $f; awk '/Ev/ {ev +=1} /Cell/ {cell += 1} END{print " ", ev, cell, cell     * 100/ev}' $f; done }
```

The result is a table.
The columns are filename, the number of the images, the number of the indexed images and the indexing rate.

```bash
$ index_rate *.stream
xg-282019-490.stream  479 451 94.1545
xg-282019-495.stream  479 462 96.4509
xg-282019-500.stream  479 462 96.4509
xg-282019-505.stream  479 462 96.4509
xg-282019-510.stream  479 433 90.3967
xg-282019-515.stream  479 165 34.4468
xg-282019-520.stream  479 2 0.4175378
```

The distance 50.0 mm looks good.

Let’s refine the beam center and the distance of the whole detector, while keeping relative positions and rotations of individual sensors fixed.
To do this, we specify level 0 (`-l0`).
We allow the refinement of the camera length (--camera-length).

```bash
for len in 490 495 500 505 510; do  align_detector -g sacla-26apr-tutorial-$len.geom -o sacla-26apr-tutorial-$len-lv0.geom xg-282019-$len.bin -l0  --camera-length --panel-totals 2>&1 |tee sacla-26apr-tutorial-$len-lv0.log; done  
```

This prints a log of messages but finishes in a few seconds.

To check how much shifts were applied, check the last lines of the log files.
Because all panels moved together in this level 0 refinement, you can just look at the first panel, which is called `prb00` in CITIUS and `q0` in MPCCD.

```bash
$ grep prb00 *.log # use q0 for MPCCD  
sacla-26apr-tutorial-490-lv0.log:   prb00:   -0.092   -0.056    0.681        0.000°    0.000°    0.000°
sacla-26apr-tutorial-495-lv0.log:   prb00:   -0.093   -0.052    0.232        0.000°    0.000°    0.000°
sacla-26apr-tutorial-500-lv0.log:   prb00:   -0.093   -0.051   -0.228        0.000°    0.000°    0.000°
sacla-26apr-tutorial-505-lv0.log:   prb00:   -0.094   -0.053   -0.689        0.000°    0.000°    0.000°
sacla-26apr-tutorial-510-lv0.log:   prb00:   -0.095   -0.055   -1.169        0.000°    0.000°    0.000°
```

The first three columns are translations along X, Y, Z in mm.
If you add this to the initial distance, 49.0 mm becomes 49.681 mm, 49.5 mm becomes 49.732 mm, 50.0 mm becomes 49.762 mm and 50.5 mm becomes 49.811 mm.
Thus, despite initial value dependency, the program is insisting that the real distance is around 49.8 mm.

Also note that the beam center was corrected by ~ (-0.09, 0.05) mm.
Because the pixel size of CITIUS is 72.6 um, the shift is more than 1 px.

Now that we applied Bravais lattice constraints, we should check the distribution of unit cell parameters again.
When we can be certain that the distribution is unimodal, you can use a command line tool:

```bash
$ bash ~/scripts/cell.sh xg-282019-500.stream
79.55  79.55  38.16  90.00  90.00  90.00 sigma   0.09   0.09   0.10   0.00   0.00   0.00
```

This command **should not be used on the indexing results without prior cell information**.
Without it, the indexing results almost certainly contain many outliers and the mean values can be misleading.

With new parameters at hand, we perform the second round of indexing and optimization in the `clen-test2` directory.

```bash
cd ..
mkdir clen-test2
cd clen-test2

ln -s ../clen-test/282019.lst
ln -s ../clen-test/sacla-26apr-tutorial-500-lv0.geom sacla-26apr-tutorial-500.geom
cp ../clen-test/sfx.cell .
vim sfx.cell # Update the cell parameters to the newly found values

qsub -v TARGET=282019.lst,CLEN=500 index-xg-p8-mille-clen.sh
```

The index rate slightly improved.

```bash
$ index_rate *.stream
xg-282019-500.stream  479 464 96.8685
```

Refine the distance and the beam center again:

```bash
len=500 align_detector -g sacla-26apr-tutorial-$len.geom -o sacla-26apr-tutorial-$len-lv0.geom xg-282019-$len.bin -l0  --camera-length --panel-totals 2>&1 |tee sacla-26apr-tutorial-$len-lv0.log
```

and check the change.

```bash
$ grep prb00 *.log
sacla-26apr-tutorial-500-lv0.log:   prb00:    0.002    0.002   -0.016        0.000°    0.000°    0.000°
```

Now the change is very small and we can consider the detector distance and the beam center have been converged.

Check the new unit cell parameters:

```bash
$ bash ~/scripts/cell.sh xg-282019-500.stream
 79.28  79.28  38.03  90.00  90.00  90.00 sigma   0.07   0.07   0.05   0.00   0.00   0.00
```

## Optimization of spot finding parameters

CrystFEL has several spot finding algorithms.
Our recommendation is the `peakfinder8` algorithm.
It uses radial averages to estimate the background level.
Compared to the `zaef` algorithm, it usually provides higher indexing rates.

There are four parameters you can tweak: `threshold`, `min-snr`, `local-bg-radius` and `min-pix-count`.
The defaults are 0, 5, 3 and 2 respectively.
We found that `min-snr` is the most important parameter.
We usually try from 4 to 6 by 0.5.
Sometimes non-zero `threshold` (e.g. 100) is better.
`local-bg-radius` and `min-pix-count` rarely need tweaking.

```bash
ln -s ../clen-test2/sacla-26apr-tutorial-500-lv0.geom .
ln -s ../clen-test/282019.lst .
cp ../clen-test2/sfx.cell .
vim sfx.cell # Update cell parameters

cp /home/sacla_sfx_app/packages/scripts/index-xg-p8.sh .
vim index-xg-p8.sh # Update the geometry file name

qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=0,SNR=5.0 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=0,SNR=5.5 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=0,SNR=4.5 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=0,SNR=6.0 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=0,SNR=6.5 index-xg-p8.sh
```

SNR 6.0 looks good.
Let's test if a higher `threshold` is better.

```bash
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=100,SNR=6.0 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=100,SNR=6.5 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=100,SNR=5.5 index-xg-p8.sh
```

`threshold` does not matter in this case.

Let's use `--snr=6.0 --threshold=0`.

## Bulk indexing and individual panel refinement

**TODO**