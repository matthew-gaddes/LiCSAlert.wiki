LiCSAlert is controlled through licsalert_monitoring_mode(), and the arguments this requires are detailed on:  LINK.  

Before delving into the detail of calling LiCSAlert, this page provides a high-level overview of how it can be used.  

1. Epoch vs. pixels in the baseline data.  
ICA requires a consistent set of pixels throughout time.  Therefore, a single bad epoch (e.g. with extensive snow cover) which removes many pixels from only a single epoch can result in these pixels being lost from all epochs.  Therefore, LiCSAlert automatically drops some epochs to produce a compromise in the number of epochs retained and the number of pixels this results in.  

The figure below details this (and is output to the baseline_pixel_selection directory) for Laguna del Maule (Chile).  Top left:  The current mask of pixels that are nan at least once.  Bottom left:  The number of non-nan pixels for each epoch (note that seasonal snow cover in the southern hemisphere winter causes the seasonal variation), with epochs in yellow showing those that have been selected.  Note that only summer epochs with good coherence are being retained.  Top right: Cumulative displacement with the current mask applied.  Bottom right: the number of pixels that are never nan as the number of epochs selected increases (red dot shows the current selection).  

<img  alt="image" src="https://github.com/user-attachments/assets/494529b4-2c81-47fc-b2fe-65e698250d44" />

The figure below details the selection process, showing how the number of pixels (orange, right hand axis) decreases as more epochs are included.  The Epoch metric value described the quality of the resulting time series (and is the product of the number of pixels and the number of epochs), showing the maxima (dashed vertical line) for this selection of pixels and epochs.  

<img width="903" height="833" alt="image" src="https://github.com/user-attachments/assets/e7bf1ccc-1efc-4cbe-b2b9-7530db9cbd62" />

1. Checking the variance of each input dimension







2. Inspecting the Principal components

3. Inspecting the 


# 