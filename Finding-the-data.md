## Where: Globus

All ACES data is hosted at the University of Florida and is accessible via Globus. If you don't know how to navigate Globus, or don't yet have access, you can find a brief overview [here](https://github.com/ACES-CMZ/reduction_ACES/wiki/Using-Globus-to-transfer-ACES-data-(Linux)#joining--navigating).

### But _where_ on Globus?

#### Individual regions
If you want to download images for specific fields, you need to:

* Go to the file manager tab
* Select Collection = `ACES - HPG` 
* Select Path = `/rawdata/2021.1.00172.L/science_goal.uid___A001_X1590_X30a8/group.uid___A001_X1590_X30a9/`

Here you will find a lot of different directories starting with `member.uid___A001_X...` -- these are the MOUS IDs for all of our data. But how do you know which is which? You can consult either:

* [This markdown table](https://github.com/ACES-CMZ/reduction_ACES/blob/main/aces/data/tables/SB_naming.md) containing all of the fields and their corresponding 12m/7m/TP MOUS IDs
* Or [this CSV file](https://github.com/ACES-CMZ/reduction_ACES/blob/main/aces/data/tables/aces_SB_uids.csv) containing broadly the same information

For reference, a mosaic of the ACES coverage and corresponding field names ('a', 'b', etc.) can be found [here](https://data.rc.ufl.edu/secure/adamginsburg/ACES/mosaics/mosaic_number_and_letter_map_withgrid.png).