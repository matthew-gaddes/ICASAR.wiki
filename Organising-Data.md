To recover spatially independent sources, each interferogram is considered a variable, and each pixel an observation. In the style of most ICA literature, we therefore organise each interferogram as a row
vector. For a time series of _i_ interferograms each of p pixels, this produces an input matrix of size _i × p_

The data do not need to be mean centred (i.e. the mean of each row set to 0 ), but the outputs (spatial sources and time courses) return mean centred mixtures. Should a user wish to reconstruct the
time series using a selection of the recovered sources, the mean centering process should be performed
by the user in order for its reverse to be performed on the reconstructed time series.

Masked arrays are used to convert between row vectors and 2 D images. The figure below shows a _data
matrix_, its associated _pixel mask_, and the effect of applying the _pixel mask_ to one of the row
vectors.

![figure_1](https://user-images.githubusercontent.com/10498635/75790357-fe216100-5d62-11ea-863b-d153e55a1180.png)
