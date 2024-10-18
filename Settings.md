```python 
licsalert_settings = {"baseline_end"        : "20170101",                               
                      "figure_intermediate" : False,
                      "figure_type"         : 'both',                             
                      "downsample_run"      : 0.5,                                
                      "downsample_plot"     : 0.5,                               
                      "residual_type"       : 'cumulative',                      
                      "t_recalculate"       : 40,                               
                      'inset_ifgs_scaling'  : 15}                               

```

1. baseline_end
    1. Format: yyyymmdd
    2. The time series is divided into an initial baseline stage during which normal behaviour is characterised (and ICA performed), and then a monitoring stage.  This date sets when the switch from one to the other occurs.  

2. figure_intermediate
    1. Format: boolean (True or False). 
    2. If this is set to True, a LiCSAlert figure will be made for all acquisition dates in a time series.  This is time consuming, but allows for greater analysis of the signals at each time step.  Showing only the three final dates, the outputs would appear as:
![image](https://github.com/user-attachments/assets/8b52a309-6c50-4157-b1de-6e697e42a9a4)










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