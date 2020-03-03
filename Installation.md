
In addition to common packages such as numpy, ICASAR also requires t-SNE and HDBSCAN. t-SNE is distributed as part of the scikit-learn package, whilst HDBSCAN is available as its own package. package-list.txt can be used to recreate the Python environment used to make the figures in this manual, but as HDBSCAN is not available from the default conda channels, it must be installed separately. 

E.g. to create an environment named icasar:
```bash
conda create --name icasar --file package-list.txt
```

and, to install HDBSCAN from Conda Forge:
```bash
conda install -c conda-forge hdbscan
```

Note that interactive plotting is confgued to work when using Spyder (a common IDE for use with
Python), and may not work if ICASAR is run in a different manner.
