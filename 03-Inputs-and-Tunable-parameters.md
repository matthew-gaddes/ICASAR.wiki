Setting the number of sources to recover _n_comp_ is generally the most important parameter to set correctly. The bootstrapping parameters, HDBSCAN parameters, and t-SNE parameters are somewhat interlinked, as by changing the total number of sources recovered (i.e. changing the number of times
the ICA algorithm is run) the number of points per cluster may need fine tuning for the clustering to work well. The t-SNE parameters do not impact on the final sources recovered, and only impact the
visualisation.

# Inputs
1. phUnw
The unwrapped phase for each pixel throughout the time series. Organised as per section 3.

2. mask
The mask to convert row vectors into 2 D images. As described in section 3

3. Figures
Boolean operator to control whether Figures are plotted.

4. scatter_zoom
Controls the size of the source previews in the 2 D scatter plots (such as Figure 3).

5. figures
Determines how figures are output.  If set to "window" (default), interactive matplotlib windows are created, if set to "png" they are saved as a .png file in _ICASAR_outputs_", and if "none", none are produced.  

# Tunable parameters
1. n_comp

This controls the number of sources that are recovered by principal component analysis (PCA) during
whitening. Generally best set to slightly higher than the number of sources through to have generated the data (discussed fully in Gaddes et al. (2018)). If it's too high, too much noise will be present for the ICA algorithm to work well, and it will struggle to converge. If it's too low, important signals may be discarded with the higher principal components.

2. bootstrapping_param

(_n_bootsrap_, _n_non_bootstrap_) This parameter sets the number of times the ICA algorithm is performed on either bootstrapped or non-bootstrapped samples of the data. e.g. (200, 0) for 200 bootstrapped samples, and no non-bootstrapped samples; (0, 20) 0 bootstrapped samples, and 20 non-bootstrapped samples; and (100, 40) for 100 bootstrapped and 40 non-bootstrapped. Note that the latter case is not advised as clustering will struggle with the dierent densities of the two types of recovered sources. Default: (200, 0)

3. hdbscan_param

(_min_cluster_size_, _min_samples_) These parameters control the clustering of the recovered sources, and are discussed in more detail in Mcinnes et al. (2017). _min_cluster_size_ sets the smallest collection of points that can be considered a cluster. _min_samples_ sets how conservative the clustering is. With larger values, more points will be considered noise. Default: (35, 10)

4. tsne_param

(_perplexity_, _early_exaggeration_) These parameters control the 2 D manifold representation of the
data, and are discussed in more detail in Maaten and Hinton (2008). perplexity should lie in the range 5 − 50 . Smaller values emphasise the local structure of the data, whilst larger values emphasise the larger structures in the data. _early_exageration_ controls the space between clusters. Default: (30,12)

5. ica_param

(_tolerance_, _max_iterations_) These parameters control the FastICA algorithm. tolerance sets the
threshold at which changes must be below for the algorithm to be considered to have converged
(i.e. with smaller values, it will take longer for the algorithm to converge). _max_iterations controls the number of iterations at which the algorithm is considered to have failed to converge. Default: (1e − 2, 150)

