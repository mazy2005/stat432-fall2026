---
id: w11-mazy2005-kmeans-cluster-stability
title: "When Is a Fourth Cluster Worth Keeping?"
author: "Zhiyuan Ma (mazy2005)"
---

Suppose K-means with three clusters repeatedly finds the same partition across random starts. With four clusters, the within-cluster sum of squares is lower, but different starts split different groups. How would you tell whether the fourth cluster reveals structure in the data or reflects competing local solutions? What would repeating the fits on the same data tell you that repeating them on subsamples would not, and how would you use both results to decide whether to keep the fourth cluster?
