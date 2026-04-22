# Purpose of the online (real-time) analysis

So far, we have discussed offline analysis.
Images become available for analysis only after a run has completed.
This imposes a latency of more than 3 minutes (5,000 images in a run at 30 Hz ~ 167 sec, plus processing time).
For beam alignment and saturation monitoring, a real-time (online) pipeline has been developed.
Here we describe how to use the online pipeline.

**NOTE:** The online version of OSTRICH supports only CITIUS.
MPCCD users should use [the online version of the former Cheetah-based pipeline](https://github.com/biochem-fan/cheetah/wiki/Online-%28realtime%29-analysis).

## Starting the analysis server

The online version of OSTRICH must be executed on the online analysis server, which is a dedicated node similar to the fast feedback (FFB) nodes at LCLS.

First, connect to the online analysis server.
**This node is accessible only from the beamline computers and not over VPN.**

```sh
ssh yourname@xu-bl2-anapc01 # or xu-bl3-anapc01 for BL3
```

Change to `/xnas/xufs06/yourname/` and make a folder for your experiment by copying a template.
Note that `/xnas` is writable only from the online analysis server.

```sh
cd /xnas/xufs06/yourname/
mkdir beamtime-2026A
cd beamtime-2026A
cp -r /xnas/xufs06/sacla_sfx_app/template/run-ostrich.sh .
```

Execute online OSTRICH and leave the terminal open.

```sh
sh run-ostrich.sh
```

(Press Ctrl-C to stop.)

## Starting the monitor

Open another terminal window in the beamline computer and connect to `xhpcfep-bl2` (or `xhpcfep-bl3` depending on your beamline).

```sh
ssh -Y yourname@xhpcfep-bl2.hpc.spring8.or.jp
```

Go to the online analysis directory and launch `ostrich-plotter`.

```sh
cd /xnas/xufs06/yourname/beamtime-2026A
source ~sacla_sfx_app/setup.sh
ostrich-plotter &
```

**TODO: add a screenshot**

Red dots and blue dots indicate the number of spots and saturated spots in an image, respectively.
The blue line indicates the hit rate (running average).
