Top level:

The top level includes the following folders.  
```
├── 12m_pointings
├── calibrated_working_images
├── data -> /orange/adamginsburg/ACES/rawdata/
├── hpglogs -> /blue/adamginsburg/adamginsburg/ACES/logs
├── images
├── mosaics
├── notebooks
├── qa2_fits
├── rawdata
├── reclean_images
├── reduction_ACES
├── sgrb2_pilot
├── upload
└── wp3_spectra_Feb2022
```

The directories of interest are data (which is a symlink to rawdata - they are the same) and upload.  

The data/rawdata directories contain the full ALMA-style file tree, which we'll discuss more below.

upload is where you have write access and can upload new files.

The other directories contain either reduction & analysis tools (notebooks, reduction_ACES, 12m_pointings), WP-specific material (sgrb2_pilot, wp3_speectra_Feb2022), mosaics (mosaics), log files (hpglogs), or images (images, qa2_fits, reclean_images).