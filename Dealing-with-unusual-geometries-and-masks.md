## Adding a mask to OSTRICH

The femtosecond laser in the experimental hutch 2 is introduced almost parallel to the X-ray beam to reduce complications in timing.
Thus, you will observe a big shadow from the laser beam stop.

An example is run 296301 (BL 2).
Without masking the shadow, OSTRICH detects many false spots (false positives) in and around the shadow and writes many non-hits as hits.
To fix this, please define a mask as follows.

First, import one run into DIALS and open it in the DIALS image viewer.
Any run is fine.

```sh
dials.import runXXX.h5 convert_stills_to_sequence=True
dials.image_viewer imported.expt
```

Set `Brightness` to 100 to better see the shadow.
Choose `[Actions]-[Show Mask Tool]` in the menu.
Click the `Polygon` button in the `Mask tool` dialog box.
Click points around the shadow.
You can draw a polygon across multiple panels.
The viewer automatically segments the polygon into multiple polygons, one for each panel.
Click the `Polygon` button again to deactivate the polygon mode.
Click the `Save` (**not** `Save mask`) button in the `Mask tool` dialog box.
Close the image viewer.

<img width="300" height="270" alt="image" src="https://github.com/user-attachments/assets/28dd234e-dd1a-49c1-9e80-12bd8e6db29c" />

The mask coordinates are saved in `mask.phil`.

Generate a mask from the coordinates.

```sh
dials.generate_mask imported.expt mask.phil merge_imageset_mask=True
```

`merge_imageset_mask=True` makes sure that the output mask contains bad pixel information retrieved from the facility API.
This is why you should not save a mask directly in the image viewer, which does not merge bad pixel masks with user-defined masks.

Confirm this mask by loading it into DIALS.

```sh
dials.import runXXX.h5 convert_stills_to_sequence=True mask=pixels.mask
dials.image_viewer imported.expt
```

Activate the `Show mask` check box.
The shadow should be covered by red.

Once you are happy with the result, copy `pixels.mask` to the directory you are running OSTRICH.
Restart OSTRICH with the following command line argument.

```sh
--ostrich_args=" pixels.mask=../pixels.mask "
```

This must be given to the `ostrich_dispatcher.py`, not in `crystfel.args`, because this is an argument to OSTRICH, not CrystFEL.
Also note that the path is relative to a run directory (the same as `../sfx.cell` etc).

## Adding a mask to CrystFEL

The mask above is used only in spotfinding by OSTRICH.
The mask is *not* included in the resulting NXmx file or CrystFEL geometry file.

To make and use a custom CrystFEL mask, use our converter:

```
dials.python ~sacla_sfx_app/packages/scripts/mask2h5.py pixels.mask mask.h5
```

Edit your CrystFEL geometry file from:

```
mask = /entry/instrument/detector/pixel_mask
```

to:

```
mask = /pixel_mask
mask_file = ../mask.h5
```

The path is relative to the directory you are running CrystFEL.

After the change, CrystFEL no longer looks at the mask inside an NXmx file, which records bad pixel information from the facility API.
As long as you make your DIALS mask with the `merge_imageset_mask=True` option, this is not a problem, because the DIALS mask contains bad pixel information in addition to the bad region you manually defined.