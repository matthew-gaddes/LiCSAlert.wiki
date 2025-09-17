To perform ICA, the dimensionality of the data are first reduced using principal component analysis.  When applying ICA spatially, the input has as many dimensions as there are input images (normally tens to hundreds), and this must be reduced to around ten.  To evaluate how well PCA can reduce the dimensionality of the data without degrading it, we can plot the sum of the variance in each principal component direction:

<img alt="01_pca_variance_line" src="https://github.com/user-attachments/assets/820914ff-874b-43a4-91ef-9b78ff0df986" />

If the line was linear, this would suggest that all dimensions contributed equally to the variance of the data.  However, the curved nature of this shows that the first principal components capture the majority of the variance, and subsequent ones much less.  Ideally, we would like 100% of the variance to be contained in the ~10 principal components we use, but this is rarely possible in practise.  

This contrasts with an temporal example, in which the curve is closer to the linear case, suggesting that a large amount of the variance of the data is lost when only ~10 dimensions have been selected:

<img  alt="01_pca_variance_line" src="https://github.com/user-attachments/assets/7308bf6e-0e51-44e8-b2ff-26a6632f1afd" />