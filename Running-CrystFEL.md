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

Note: due to the stochasticity in the algorithms and various changes to the software stack, you will probably get different values from the numbers in this tutorial. If your results are significantly different from the text, please contact me.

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

<img width="800" height="303" alt="cell_explorer" src="https://github.com/user-attachments/assets/27b860b8-e910-4c12-8dd7-1109b1d2c57e" />

You can use the mouse wheel to zoom in and out.
You can drag on the histogram to select a subregion of the histogram.
Select the main peaks in the a, b, c, alpha, beta and gamma panels and press `Ctrl-F` (or `[Tools]-[Fit cell]` in the menu) to fit Gaussian distributions.

Histogram bins are sometimes too wide (coarse) and the fit can be inaccurate.
For example, the fitted standard deviation might be negative!
Press `+` once or twice to make bins finer.
If bins become too fine, press `-` to make them coarser.
Adjust bins in each histograms (a, b, c, alpha, beta, gamma) and press `Ctrl-F` again to refresh fitting.

Here we get the putative cell parameters 38.17, 79.45, 79.71, 89.83, 89.82, 89.88.
We know this is a tetragonal lysozyme, so b must equal to c and all three angles must be 90.0.
However, CrystFEL does not apply Bravais lattice constraints and report cells in the primitive setting when no prior cell information is provided.

To go further, we should round these numbers to obey the tetragonal lattice constraints.
We will use 79.6, 79.6, 38.2, 90, 90, 90.
These values are not very accurate because the diffraction geometry has not been optimized yet.
So we took only one digit after the decimal place.

If you have a CCP4 license, you can use `othercell` by Phil Evans to explore the metric symmetry:

```sh
$ othercell
Type cell >>
38.2 79.5 79.7 89.8 89.8 89.9
Type lattice type >>
P
Type target cell, or eof (control/D) for no target >>
<<<<<<<<<<<
Lattice point group: P 4 2 2
 within angular tolerance    3.0 (reset with eg -tol[erance] 5)

                      Lattice cell:    79.60   79.60   38.20      90.00   90.00   90.00
Lattice unit cell after reindexing:    79.50   79.70   38.20      89.80   89.90   89.80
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

First, make a `clen-test` directory and change to it.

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
cp ../282019-0/282019.geom orig.geom # all geometries are idential so you can use one from any runs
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
c = 38.2 A
al = 90.0 deg  
be = 90.0 deg  
ga = 90.0 deg
```

Unlike earlier versions, CrystFEL 0.12 respects the Bravais lattice constraints in indexing and cell refinement when a cell file is specified.

Submit indexing jobs.
Copy `/home/sacla_sfx_app/packages/scripts/index-xg-p8-mille-clen.sh` and update the geometry file name in the `-g` argument to `indexamajig`.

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

indexamajig -i $TARGET.lst -o $OUTPUT -j 16 -g sacla-REPLACEME-$CLEN.geom -p ./sfx.cell --indexing=xgandalf \ 
     --peaks=peakfinder8 --threshold=0 --min-pix-count=2 --local-bg-radius=3 --min-snr=5.0 --int-radius=3,4,7 \ 
     --mille --mille-file=$OUTPUT_MILLE
```

Note the `-mille` and `--mille-file` arguments.
They instruct `indexamajig` to write information (calculated and observed spot positions and gradients) necessary for geometry refinement.

Submit jobs:

```bash
for len in `seq 490 5 520`; do
    qsub -v TARGET=282019.lst,CLEN=$len index-xg-p8-mille-clen.sh;
done
```

Do not panic! If you are unfamiliar with for-loops in BASH, the above command is equivalent to the followings:

```bash
qsub -v TARGET=282019.lst,CLEN=490 index-xg-p8-mille-clen.sh;
qsub -v TARGET=282019.lst,CLEN=495 index-xg-p8-mille-clen.sh;
qsub -v TARGET=282019.lst,CLEN=500 index-xg-p8-mille-clen.sh;
qsub -v TARGET=282019.lst,CLEN=505 index-xg-p8-mille-clen.sh;
qsub -v TARGET=282019.lst,CLEN=510 index-xg-p8-mille-clen.sh;
qsub -v TARGET=282019.lst,CLEN=515 index-xg-p8-mille-clen.sh;
qsub -v TARGET=282019.lst,CLEN=520 index-xg-p8-mille-clen.sh;
```

If you are working not on SACLA HPC, but locally, run the following (much slower):

```bash
for len in `seq 490 5 520`; do
    TARGET=282019.lst CLEN=$len bash index-xg-p8-mille-clen.sh
done
```

Use `qstat -u YOUR_ACCOUNT_NAME` to see the status of your jobs.
Wait a few minutes until all jobs finish.

Examine the indexing rate. The `index_rate` command is a bash function defined in our `setup.sh` as follows.

```bash
index_rate() {
    for f in "$@"; do
        echo -n $f;
        awk '/Ev/ {ev +=1} /Cell/ {cell += 1} END{print " ", ev, cell, cell * 100/ev}' $f;
    done
}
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
`align_detector` takes the input (original) geometry file name (`-g`), the output (refined) geometry file name (`-o`) and Millepede file(s).
We specify level 0 (`-l0`) to refine all panels as one single rigid body.
We allow the refinement of the camera length (`--camera-length`).

```bash
for len in 490 495 500 505 510; do
  align_detector -g sacla-26apr-tutorial-$len.geom -o sacla-26apr-tutorial-$len-lv0.geom xg-282019-$len.bin \
                 -l0 --camera-length --panel-totals 2>&1 | tee sacla-26apr-tutorial-$len-lv0.log;
done  
```

This prints a log of messages but finishes in a few seconds.

To check how much shifts were applied, look at the last lines of the log files.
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
If you add the Z shift to the initial distance, 49.0 mm becomes 49.681 mm, 49.5 mm becomes 49.732 mm, 50.0 mm becomes 49.762 mm and 50.5 mm becomes 49.811 mm.
Thus, despite tiny initial value dependency, the program is insisting that the real distance is around 49.8 mm.

Also note that the beam center was corrected by ~ (-0.09, 0.05) mm.
Because the pixel size of CITIUS is 72.6 um, the shift is more than 1 px.

Now that we applied Bravais lattice constraints, we should check the distribution of unit cell parameters again.
When we can be certain that the distribution is unimodal, you can use a command line tool instead of the `cell_explorer` GUI.

```bash
$ bash ~/scripts/cell.sh xg-282019-500.stream
79.55  79.55  38.16  90.00  90.00  90.00 sigma   0.09   0.09   0.10   0.00   0.00   0.00
```

This command **should not be used on the indexing results without prior cell information**.
Without it, the indexing results almost certainly contain many outliers and the mean values can be misleading.

With new unit cell parameters at hand, let's perform the second round of indexing and optimization in the `clen-test2` directory.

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
len=500 align_detector -g sacla-26apr-tutorial-$len.geom -o sacla-26apr-tutorial-$len-lv0.geom xg-282019-$len.bin \
    -l0 --camera-length --panel-totals 2>&1 | tee sacla-26apr-tutorial-$len-lv0.log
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

**Note to users of earlier CrystFEL versions**:
CrystFEL 0.11 introduced `align_detector` and removed `geoptimiser` and `detector-shift`.
Stream files written by CrystFEL >= 0.11 do not have `predict_refine/det_shift` attributes and are incompatible with these commands from earlier versions.

## Optimization of spot finding parameters

CrystFEL has several spot finding algorithms.
Our recommendation is the `peakfinder8` algorithm, which uses radial averages to estimate the background level.
Compared to the `zaef` algorithm, it usually provides higher indexing rates.

Note that we do not use OSTRICH’s spot list for indexing in CrystFEL.
Otherwise you have to repeat hit finding in OSTRICH many times, which takes long and wastes disk space.
The spot finding quality in OSTRICH is not very important, as long as it can distinguish hits from non-hits.
If you tune parameters, you might get 0.5 % more hits, but these additional images tend to be very weak and do not contribute much signal anyway.
I do not think it is worth the effort and computational cost.

The `peakfinder8` algorithm have four parameters you can tweak: `threshold`, `min-snr`, `local-bg-radius` and `min-pix-count`.
The defaults are 0, 5, 3 and 2 respectively.
My experience indicated that `min-snr` is the most important parameter.
I usually try from 4 to 6 by 0.5.
If 6 give the best, I extend the range to 6.5 or 7.0.
For `threshold`, the default value, 0, is usually fine but sometimes 100 is better.
`local-bg-radius` and `min-pix-count` rarely need changing.

Set up the `spotfind-test` directory as follows:

```bash
cd ..
mkdir spotfind-test
ln -s ../clen-test2/sacla-26apr-tutorial-500-lv0.geom .
ln -s ../clen-test/282019.lst .
cp ../clen-test2/sfx.cell .
vim sfx.cell # Update the unit cell parameters

cp /home/sacla_sfx_app/packages/scripts/index-xg-p8.sh .
vim index-xg-p8.sh # Update the geometry file name

qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=0,SNR=4.5 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=0,SNR=5.0 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=0,SNR=5.5 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=0,SNR=6.0 index-xg-p8.sh
```

CrystFEL 0.12.0 has [a bug that creates an empty `mille-data.bin`](https://github.com/taw10/crystfel/issues/23), even when Millepede output is not requested by `--mille`. This bug has already been fixed in the development version. You can safely delete the file.

```
$ index_rate *.stream
xg-282019-p8-th0-snr4.5-minpix2-lbg3.stream  479 465 97.0772
xg-282019-p8-th0-snr5.0-minpix2-lbg3.stream  479 464 96.8685
xg-282019-p8-th0-snr5.5-minpix2-lbg3.stream  479 465 97.0772
xg-282019-p8-th0-snr6.0-minpix2-lbg3.stream  479 466 97.286
```

SNR 6.0 looks the best.
Let's test if a higher `min-snr` and/or `threshold` is better.

```bash
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=0,SNR=6.5 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=100,SNR=5.5 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=100,SNR=6.0 index-xg-p8.sh
qsub -v TARGET=282019.lst,MPX=2,LBG=3,THRESH=100,SNR=6.5 index-xg-p8.sh
```

```
$ index_rate *.stream
xg-282019-p8-th0-snr4.5-minpix2-lbg3.stream  479 465 97.0772
xg-282019-p8-th0-snr5.0-minpix2-lbg3.stream  479 464 96.8685
xg-282019-p8-th0-snr5.5-minpix2-lbg3.stream  479 465 97.0772
xg-282019-p8-th0-snr6.0-minpix2-lbg3.stream  479 466 97.286
xg-282019-p8-th0-snr6.5-minpix2-lbg3.stream  479 465 97.0772
xg-282019-p8-th100-snr5.5-minpix2-lbg3.stream  479 465 97.0772
xg-282019-p8-th100-snr6.0-minpix2-lbg3.stream  479 466 97.286
xg-282019-p8-th100-snr6.5-minpix2-lbg3.stream  479 465 97.0772
```

`threshold` did not matter in this case.

This concludes that the best spotfinding parameters are `--snr=6.0 --threshold=0 --min-pix-count=2 --local-bg-radius=3`.

## Bulk indexing and individual panel refinement

To refine individual panels, we need more indexed images.
Let's process all images in the new `indexing` directory.

```sh
cd ..
mkdir indexing
cd indexing

cp ../spotfind-test/sfx.cell .
ls ../*/run*.h5 | sort > Lysozyme.lst # make the run list
ln -s ../clen-test2/sacla-26apr-tutorial-500-lv0.geom .

cp /home/sacla_sfx_app/packages/scripts/bulk-index.sh .
cp /home/sacla_sfx_app/packages/scripts/run-index-mille.sh .
```

Edit the `indexamajig` arguments in the `run-index-mille.sh`.
You should update the geometry file name (`-g`) and spot finding parameters (`--threshold` and `--min-snr`).

```bash
indexamajig -i - -o $OUTPUT -j 16 -g sacla-26apr-tutorial-500-lv0.geom \
   -p ./sfx.cell --indexing=$METHOD --mille --mille-file=$OUTPUT_MILLE \
   --peaks=peakfinder8 --threshold=0 --min-snr=6.0 --min-pix-count=2 --local-bg-radius=3 --int-radius=3,4,7 <<EOF  
$TARGET
EOF
```

To process multipple runs quickly, we use 10 full nodes from the `psmall` queue.
Each node (48 cores) runs three sub-jobs, 16 cores each.

`bulk-index.sh` is the master script that should be submitted to the queue system.
It internally launches many `run-index-mille.sh` processes on allocated nodes.

```bash
qsub -v TARGET=Lysozyme.lst,METHOD=xgandalf -q psmall -l nodes=10:ppn=48 bulk-index.sh
```

If the queue is busy and your job does not start, reduce the number of nodes from 10 to a smaller number.
You can also run this in your priority queue but do not use all nodes;
Otherwise OSTRICH jobs will pile up.

When the job is done, combine all stream files and get a summary statistics.

```bash
$ cat parts/run2820*.stream > Lysozyme.stream
$ summary_stream Lysozyme.stream

12672
13322
 79.28  79.28  38.03  90.00  90.00  90.00 sigma   0.09   0.09   0.06   0.00   0.00   0.00
```

`summary_stream` is defined in `setup.sh` and prints the number of indexed crystals, the number of hits, the unit cell parameters and their standard deviations.

Perform detector alignment.

```bash
align_detector -g sacla-26apr-tutorial-500-lv0.geom -o sacla-26apr-tutorial-500-opt.geom \
    mille/run2820{19..33}-*.bin -l1 --camera-length --panel-totals 2>&1 | tee sacla-26apr-tutorial-500-opt.log
```

This time we use Mille data files for runs 282019 to 282033.
The last run (282034) is excluded from the refinement to use it for cross-validation later.
We specify `-l1` instead of `-l0` to refine individual sensor panels.

This prints the following warning but this can be safely ignored.
We are combining results from multiple `indexamajig` runs, so the modification times are obviously different.

> WARNING: The modification times of the Mille data files differ by more than one minute.
> This suggests that they might have come from different runs of indexamajig.
> If this is not the case, then there is no problem and you can ignore this warning.
> However, if Mille files have been mixed up between indexamajig runs, then the detector alignment results will be wrong.

The alignment should finish in a few seconds.
The final lines print the applied corrections.

```
    Name   Tx (mm)  Ty (mm)  Tz (mm)           Rx        Ry        Rz
   prb00:   -0.025    0.121   -0.089        0.000°    0.000°    0.045°
   prb01:   -0.061    0.007   -0.089        0.000°    0.000°   -0.010°
   prb02:   -0.069   -0.008   -0.089        0.000°    0.000°    0.030°
   prb03:   -0.084    0.033   -0.089        0.000°    0.000°    0.091°
   prb04:   -0.001   -0.001   -0.089        0.000°    0.000°   -0.015°
   prb05:    0.038   -0.075   -0.089        0.000°    0.000°   -0.019°
   prb06:    0.055   -0.066   -0.089        0.000°    0.000°   -0.056°
   prb07:    0.104    0.024   -0.089        0.000°    0.000°   -0.066°
```

You should index all runs again using the new geometry file `sacla-26apr-tutorial-500-opt.geom`.

```bash
cd ..
mkdir indexing-opt
cd indexing-opt

cp ../indexing/sfx.cell .
vim sfx.cell # Update the unit cell parameters
cp ../indexing/sacla-26apr-tutorial-500-opt.geom .
ln -s ../indexing/Lysozyme.lst .

cp ../indexing/bulk-index.sh .
cp ../indexing/run-index-mille.sh .
vim run-index-mille.sh # Update the geometry file name to sacla-26apr-tutorial-500-opt.geom

qsub -v TARGET=Lysozyme.lst,METHOD=xgandalf -q psmall -l nodes=10:ppn=48 bulk-index.sh
```

Then merge stream files with `process_hkl` or `partialator`.
From now on, there is nothing specific to SACLA.

Tips for merging and advanced geometry refinement (e.g. tilt) will be added later.