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

 selection of centroids at the beginning of the algorithm can dictate the clusters formed. instead of true clusters we might get clusters which are equidist from centroid selected. k-means ++ is the solution for this. 

   
choosing the right num of clusters - elbow method - plot WCSS vs optimal no: of clusters. 

**Hierarchical clustering**

two type
* agglomerative - bottom up
* divisive - opposite of agglomerative 

Agglomerative 

Step 1 : Make each data point a single point cluster -> that forms N clusters
Step 2 : Take the 2 closest data points and make them one cluster -> that forms N-1 clusters
Step 3 : Take the two closest clusters and make them one cluster -> that forms N-2 clusters
Step 4 : Repeat step 3 until we have only one cluster
Finish

Euclidean distance b/w p1 & p2 = sqrt root of ((x2-x1)^2 + (y2-y1)^2 )

Dendograms

memory of HC algorithm

dissimilarity threshold is set. once the threshold is set, we will see how many clusters r there with euclidean dist below this threshold 

optimal number of clusters - better to find them by using threashold to cut the largest euclidean distance in Dendograms 

