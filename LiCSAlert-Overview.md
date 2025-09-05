LiCSAlert comprises of two parts.  The first (which was previously published as the ICASAR algorithm) performs Independent Component Analysis (ICA) on a time series of interferograms, and the second fits each interferogram in the time series using the independent components (ICs) that were found.  

# Independent Component calculation
ICA could be run using an algorithm such as FastICA on the time series, but every time this was performed slightly different ICs are likely to be recovered, and in a different order.  Consequently, the LiCSAlert algorithm uses a process to find robust ICs, which is shown below (from Gaddes et al., 2019):

<img alt="figure_1_robust_sources" src="https://github.com/user-attachments/assets/ddb4c19c-eb65-4362-8cf9-561db6319ff3" />

The core logic of this is to run FastICA multiple times and compare the sources recovered.  Those that are recovered every time are considered the most robust sources, and those that are recovered only occasionally the least.  Bootstrapping is performed to vary the input data slightly, and the unmixing matrix (W) that FastICA solves is initiliased differently every time.  HDBSCAN and TSNE are used to cluster the multiple ICs and display them in 2D (respectively).  

The figure below shows a representative result when this process is applied to a time series of Sentinel-1 interferograms at Sierra Negra (Galapagos Archipelago, Ecuador).  The colour of each point shows which cluster the IC was assigned to (and was found using HDBSCAN), and the position in the 2D space was found using TSNE, with similar points lying close together.  The most compact and isolated cluster is shown in blue, and interpreted as isolating inflation of the caldera floor:


<img alt="figure_4" src="https://github.com/user-attachments/assets/1a01b264-ddba-44d8-8e4f-aa6545072f2e" />


# Time series reconstruction using Independent Components.  