As of September 2023, there are several full-field mosaics available.  These are _mostly_ in a science-ready state: they have a single common beam, they are well-cleaned, and they include _most_ of the fields.  However, you will find occasional blemishes that come from incomplete reprocessing of the data: Some fields are missing in some cases, some channels are missing from some of the cubes.

We have one cube in which the full set of total power, 7m, and 12m data have been combined:
```
659G Sep  9 07:22 mosaics/cubes/HNCO_7m12mTP_CubeMosaic.fits
```

And three cubes including only the 12m array data:
```
634G Sep  9 17:15 mosaics/cubes/CS21_CubeMosaic.fits
740G Sep 11 01:48 mosaics/cubes/SiO21_CubeMosaic.fits
634G Sep 11 11:26 mosaics/cubes/HC3N_CubeMosaic.fits
```

As you can see, those cubes are enormous, probably too big for most people to download and examine locally.

We have therefore made cubes that are downsampled by 9x9 (81x in area).  These are _not_ science-ready: their headers may have incorrect information about beam and flux units and the pixels undersample the beam.  However, they are excellent for quick-look analysis, and they capture most of the structure on large scales quite well.  

```
7.9G Sep 11 19:50 mosaics/cubes/CS21_CubeMosaic_downsampled9.fits
8.2G Sep 11 22:28 mosaics/cubes/HNCO_7m12mTP_CubeMosaic_downsampled9.fits
9.2G Sep 12 01:57 mosaics/cubes/SiO21_CubeMosaic_downsampled9.fits
7.9G Sep 12 05:48 mosaics/cubes/HC3N_CubeMosaic_downsampled9.fits
```