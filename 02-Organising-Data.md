### Spatial data

To recover spatially independent sources, each interferogram is considered a variable, and each pixel an observation. In the style of most ICA literature, we therefore organise each interferogram as a row
vector. For a time series of _i_ interferograms each of p pixels, this produces an input matrix of size _i × p_

The data do not need to be mean centred (i.e. the mean of each row set to 0 ), but the outputs (spatial sources and time courses) return mean centred mixtures. Should a user wish to reconstruct the time series using a selection of the recovered sources, the mean centering process can be reversed by adding mixtures_mean back to the product of the time courses and the spatial sources.  

Masked arrays are used to convert between row vectors and 2 D images. The figure below shows a _data
matrix_, its associated _pixel mask_, and the effect of applying the _pixel mask_ to one of the row
vectors.

![figure_1](https://user-images.githubusercontent.com/10498635/75790357-fe216100-5d62-11ea-863b-d153e55a1180.png)

### Temporal data
ICASAR also supports the use of temporal data, such as GPS time series.  Given mixtures that are instead of this form:

![temporal_mixtures](https://user-images.githubusercontent.com/10498635/93583857-613fb180-f99c-11ea-93b3-61ed6b67b95b.png)

The clusters can be explored.  It appears that there are three compact and isolated clusters that relate to real sources (blue, green, and orange), but the red and purple clusters are surrounded by grey points (labelled as noise by HDBSCAN), and are likely to correspond only to noise terms.  

![interative_clustering](https://user-images.githubusercontent.com/10498635/93583852-600e8480-f99c-11ea-83cf-60cd82c4242a.gif)

The sources most representative of each clusters are then returned and are ordered by cluster quality.  Given the results of the previous figure, the last two components can be discarded as they are likely to be noise.  

![temporal_ICASAR](https://user-images.githubusercontent.com/10498635/93583856-60a71b00-f99c-11ea-8870-172567a86fa9.png)

These results contrast with PCA, which is unable to recover the sources well:  
![temporal_pca](https://user-images.githubusercontent.com/10498635/93584149-d1e6ce00-f99c-11ea-8b2d-f7ba8905d25a.png)

Or FastICA, which is able to recover the sources well, but provides no information on whether a source represents a true signal, or is just a noise term:  

![temporal_FastICA](https://user-images.githubusercontent.com/10498635/93584156-d3b09180-f99c-11ea-828f-26ae2ea2b89b.png)







