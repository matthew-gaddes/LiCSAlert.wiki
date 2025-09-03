LiCSAlert is primarily controlled by three dictionaries that are passed to LiCSAlert_monitoring_mode():



```python



licsalert_settings = {"baseline_end"        : "20170101",                               # end baseline stage at YYYYMMDD, need to be before the last acquisition of LiCSAlert will never monitoring anyhting.  
                      "figure_intermediate" : False,                             # if set to True, a figure is produced for all time steps in the monitoring data, which can be time consuming.  
                      "figure_type"         : 'both',                             # either 'window' or 'png' (to save as pngs), or 'both'
                      "downsample_run"      : 0.5,                                     # data can be downsampled to speed things up
                      "downsample_plot"     : 0.5,                               # and a 2nd time for fast plotting.  Note this is applied to the restuls of the first downsampling, so is compound
                      "residual_type"       : 'cumulative',                      # controls the type of residual used in the lower plot.  Either cumulative or window   
                      "t_recalculate"       : 40,                               # Number of acquisitions that the lines of best fit are calcualted over.  Larger value makes the algorithm more sensitive
                      'inset_ifgs_scaling'  : 15}                               # scales the size of the incremental and cumulative ifgs in the top row of the figure.  Smaller values gives a bigger figures.  


icasar_settings = {"n_pca_comp_start"       : 6,                                                  
                   "n_pca_comp_stop"        : 7,                                                  
                   "bootstrapping_param"    : (200, 0),                              # (number of runs with bootstrapping, number of runs without bootstrapping)                    "hdbscan_param" : (35, 10),                        # (min_cluster_size, min_samples)
                    "tsne_param"             : (30, 12),                                       # (perplexity, early_exaggeration)
                    "ica_param"              : (1e-2, 150),                                     # (tolerance, max iterations)
                    "hdbscan_param"          : (100,10),                                    # (min_cluster_size, min_samples) Discussed in more detail in Mcinnes et al. (2017). min_cluster_size sets the smallest collection of points that can be considered a cluster. min_samples sets how conservative the clustering is. With larger values, more points will be considered noise. 
                    "ifgs_format"            : 'cum',                                  # can be 'all', 'inc' (incremental - short temporal baselines), or 'cum' (cumulative - relative to first acquisition)
                    "sica_tica"              : 'sica',
                    "load_fastICA_results"   : True}

licsbas_settings = {"filtered"               : False,
                    "date_start"            : None,
                    "date_end"              : None,
                    'mask_type'             : 'licsbas',                        # "dem" or "licsbas"
                    'crop_pixels'           : None}


```


# `licsalert_settings`

## `baseline_end`
Default: `20170101`
The time series is divided into a baseline stage and monitoring stage, with this argument setting the end of the baseline stage (and so the start of the monitoring stage).  Data in the baseline stage are used to calculate the independent components (ICs), so increasing the length of this can allow for more subtle signals to be recovered.  For studying a single volcano (and not monitoring it), setting this to the last date in the time series is advisable.  

The black vertical line (here at 2017/01/01) shows the end of the baseline stage:

<img alt="image" src="https://github.com/user-attachments/assets/24901dd6-9220-43db-b013-f147fd6f6962" />



## `figure_intermediate`
Default: `False`
If this is set to True, a directory of the LiCSAlert results is created for every epoch (slow).  If this is set to False, only the final epoch is created.  It is advisable to set this to False when testing different settings, and then set it to True when these have been configured so that each epoch can be explored in detail.  

An example of the output when set to False (left), or True (right):

<img alt="image" src="https://github.com/user-attachments/assets/99a34b18-bebb-46d3-9cff-28fd4b8c5de4" />
 


## `figure_type`
Default: `both`
How to render figures: `'window'`, `'png'`, or `'both'`.

## `downsample_run`
Default: `0.5`
Spatial downsampling applied before processing to speed computation.  This factor is applied in both x and y, so a factor of 0.5 will results in 0.25 as many pixels.  



## `downsample_plot`
Default: `0.5`
Spatial downsampling applied to the cumulative and incremental interferograms that are plotted along the top of the LiCSAlert figure.  Ensuring these are small images greatly increases the plotting speed.  This is applied after downsample_run, so the effect is compound.  

<img  alt="image" src="https://github.com/user-attachments/assets/df377ec7-de3a-443e-8d1b-73b3e512c3d9" />



## `residual_type`
Default: `cumulative`
At each time step, the an inversion is performed to fit the incremental displacements using the ICs.  The residual of this inversion is recorded for each time step, and cumulatively summed through time for each pixel (producing an n_times x ny x nx data cube).  

If this is set to cumulative, the single residual value is the mean of the slice of the data cube for that time.  
If this is set to window, the residual is the ratio of the maximum residual in a window (e.g. 20 x 20 pixels) against the mean residual for all windows (tiling across the slice of the data cube).  This option can be used if there is a small but large residual that would not other wise contribute to the mean of the slice significantly.  

An example of the residual_type set to 'cumulative':

<img alt="image" src="https://github.com/user-attachments/assets/e4d40623-3a3c-4cfd-95f2-a219870a701a" />


## `t_recalculate`
Default: `40`
For the cumulative time courses and residuals, a linear trend is fitted through this, before extrapolating it one point into the future and calculating the distance the next time point lies from this line.  By setting t_recalculate to be higher, more subtle deviations from it become apparent.  

An example of the lines of best fit.  Note that these are calculated at each time step, but only ever t_recalculate is shown to ensure that they do not overlap:

<img  alt="image" src="https://github.com/user-attachments/assets/333d87ba-d1e3-4c4a-a78e-ad23b934fb49" />


## `inset_ifgs_scaling`
Default: `15`
Scales the inset incremental/cumulative interferograms along the top of the figure and can be used to improve formatting for scenes with unusual aspect ratios:
<img width="1457" height="237" alt="image" src="https://github.com/user-attachments/assets/86afd43a-ad17-446d-8be0-e789b8d8b669" />


---

# `icasar_settings`

## `n_pca_comp_start`  /  `n_pca_comp_stop`
Default: `6` /  Default: `7`

Principal component analysis (PCA) is used to reduce the dimensionality of the input data (e.g. 300) to the number of sources sought (e.g. 6).  In the case that the number of sources is known, this can be set easily.  However, for most InSAR cases, this is not known, and can have a large affect on the recovered ICs.  By setting a range (e.g. lower = 4, upper = 10), the ICs for each case are computed (which can be slow), before a user can then quickly explore how this changes the resulting ICs using the interactive figure.  

E.g.  with 6 PCs selected (top left slider), one PC is greyed out:
<img  alt="image" src="https://github.com/user-attachments/assets/e7687ad3-1fa5-4b37-a8b4-3c2414832de2" />


And with 7:
<img  alt="image" src="https://github.com/user-attachments/assets/3a451114-c546-468c-9d0b-cd0b021f21a4" />



Lower bound of principal components to test.

## 


Upper bound of principal components to test.

## `bootstrapping_param`
Default: `(200, 0)`

Tuple `(n_bootstrap_runs, n_nonbootstrap_runs)`.

## `tsne_param`
Default: `(30, 12)`

t-SNE parameters `(perplexity, early_exaggeration)`.

## `ica_param`
Default: `(1e-2, 150)`

FastICA parameters `(tolerance, max_iter)`.

## `hdbscan_param`
Default: `(100, 10)`

Clustering parameters `(min_cluster_size, min_samples)`.

> Note: If this key appears twice in a dict literal, the last one wins in Python.

## `ifgs_format`
Default: `cum`

Interferogram set: `'all'`, `'inc'` (incremental), or `'cum'` (cumulative vs first acquisition).

## `sica_tica`
Default: `sica`

Selects the ICA variant.

## `load_fastICA_results`
Default: `True`

Reuse cached FastICA outputs if available (faster reruns).

---

# `licsbas_settings`

## `filtered`
Default: `False`

Use filtered LiCSBAS products if available.

## `date_start`
Default: `None`

First acquisition to include (YYYYMMDD). `None` = earliest available.

## `date_end`
Default: `None`

Last acquisition to include (YYYYMMDD). `None` = latest available.

## `mask_type`
Default: `licsbas`

Mask source: `'dem'` or `'licsbas'`.

## `crop_pixels`
Default: `None`

Crop margin in pixels (e.g., single int or `(top, right, bottom, left)` depending on your loader).
