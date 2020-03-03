The synthetic example contains three sources stored as row vectors in _S_synth_ . In order, these are
inflation modelled as a Mogi source, a topographically correlated atmospheric phase screen (APS), and
an east-west phase gradient. Each source has an associated time course which determines how strongly
the spatial pattern features in each interferogram, and are stored as the columns of _A_dc_. We also
introduce noise in the form of a turbulent APS, and 30 of these are stored in _N_dc_. These are mixed together (_A_dc_ × _S_synth_) + _N_dc_ to form a daisy chain of interferograms. We wish to recover the three sources and their time courses.

The first figure shows how much of the cumulative variance of the high-dimensional data is retained when only a subset of these are retained (i.e. when four components are retained, a 4D representation of the data is utilised).  This figure can help to determine the number of components to select, with an ideal selection being the minimum number that can retain the majority of the cumulative variance.  In the example case, retaining around six components retains over 90% of the cumulative variance, despite reducing the dimensionality significantly.  
![01_pca_variance_line](https://user-images.githubusercontent.com/10498635/75797487-2746ef00-5d6d-11ea-979e-fa5967131051.png)

<br><br/>

The second figure shows the sources/components and their time courses as recovered by PCA.  It can be worthwhile to explore changing the number of components (_n_comp_) that PCA recovers, as too few will omit important signals, whilst too few will incorporate too much noise. 
![figure_2](https://user-images.githubusercontent.com/10498635/75795976-f49bf700-5d6a-11ea-8bad-69de4aa8ef1a.png)

<br><br/>

The third figure shows the results of the 200 bootstrapped runs of sICA. This can be explored through hovering over each point to reveal its spatial map.

![03_clustering_and_manifold](https://user-images.githubusercontent.com/10498635/75797949-c966d700-5d6d-11ea-9378-5e3cc5f0c6d6.png)
<br><br/>

The fourth figure shows the sources and their time courses that are chosen by ICASAR.  When compared to figure 2, it can be seen that the topographically correlated atmospheric phase screen (APS) is recovered in source 1, the deformation signal in source 2, and the east-west phase gradient in source 3.  Sources 4 and 5 appear to correspond to noise terms, though part of the topographically correlated APS can be seen in 4.  

![04_ICASAR_sourcs_and_tcs](https://user-images.githubusercontent.com/10498635/75798075-f74c1b80-5d6d-11ea-8ae5-7847c41d23a1.png)

