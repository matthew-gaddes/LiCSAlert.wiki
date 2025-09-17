When figures are not set to 'png' (i.e. to 'window' or 'both') an interactive figure is presented to allow a user to fine tune the number of ICS.  In this figure, each point represents one of ICs recovered during the multiple ICA runs.  They are placed in the 2D space by TSNE, with points that are close to each other having a high similarity.  They are coloured using a clustering algorithm HDBSCAN, and the key parameters for these settings can be adjusted using the sliders on the bottom and left of the figure.  As the an IC is chosen from the centre of each cluster, only the HDBSCAN parameters change the number of ICs.  

The number of PCs used to calculate the ICS can also be selected at the top of the figure.  Unused PCs are shown in the top right with reduced opacity and are not used to calcaulte the ICs.  By increasing the number of PCs, the effect on the ICs recovered can be explored.  

<img  alt="04_clustering_and_manifold_results" src="https://github.com/user-attachments/assets/1f3eb7a6-1066-4999-a1a2-155c8fb1536d" />

When the ICs have been selected, figures similar to the PCA figures are produced for these.  The correlations figure (below) is a key LiCSAlert product for interpreting the ICs that are recovered.  

<img  alt="03_ICA_sources_correlations" src="https://github.com/user-attachments/assets/ddf93123-606e-46f4-9dc3-f881fb962234" />

<img  alt="03_ICA_sources_time" src="https://github.com/user-attachments/assets/b918a9d7-0805-4e01-b223-2df625328ec1" />

