Clustering is similar to classification, but the basis is diff. In clustering u dont know wht u r looking for, & u r trying to identify some segments or clusters in ur data. When u use clustering algorithms on ur dataset, unexpected things can suddenly pop up like structures, clusters & grouping u have never thought of otherwise

* K-means clustering 
* Hierarchical clustering

**K-means clustering **

* step 1 : Choose the number k of clusters
* step 2 : select at random k points the centroids (not necessarily from ur dataset) 
* step 3 : assign each data point to closest centroids --> That forms k clusters 
* step 4 :  compute and place the new centroid of each cluster 
* step 5 :  reassign each data point to the new closest centroid. if any reassignments took place, go to step 4, else go to FINISH

Random initialization trap 

 

