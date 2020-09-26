Sometimes we work with dataset composed of only 2 independent variables for: 
1. We needed 2 dimensions 2 visualize better how MLmodels worked 
2. whtever is the original number of our independent variables, we can often end up with 2 independent variables by applying an appropriate dimensionality reduction technique 

There are two types of Dimensionality Reduction techniques : 
1. Feature Selection
* Backward Elimination 
* Forward Selection
* Backward Elimination 
* Score Comparison

2. Feature Extraction 
* Principal Component Analysis (PCA)
* Linear Discriminant Analysis (LDA)
* Kernel PCA 
* Quadratic Discriminant Analysis (QDA) 

## Principal Component Analysis (PCA)

Most used unsupervised algorithm and popular Dimensionality Reduction algorithm. It is used for operations such as 
* Noise filtering
* Visualization
* Feature Extraction
* Stock market predictions
* Gene data analysis 

Goal to identify correction b/w variables and identify patterns in data 
https://plotly.com/python/pca-visualization/

PCA is trying to learn relationship b/w x & y values.  

## Linear Discriminant Analysis (LDA)

Used in preprocessing step and goal is to project dataset to lower dimensional space. LDA is diff from PCA because in addition to finding the component axises with LDA we r interested in the axes that maximize the separation b/w multiple classes. project feature space to small subspace while maintaining the class discriminatory information. 

Both PCA & LCA r linear transformation techniques used for dimensional reduction. PCA is described as unsupervised but LDA is supervised because of the relation to the dependent variable. 

* PCS - component axes that maximize the variance
* LDA - maximizing the component axes for class separation 