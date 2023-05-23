## Installation on local computer

1) Download ArrayFire: https://arrayfire.com/binaries/

2) If you're having trouble, it's probably due to your security settings

* Go to settings/security & privacy/general (Mac)
* Click the lock to make changes
* Click open anyway to allow ArrayFire to download

3) Install in R
```

if (!requireNamespace("devtools", quietly = TRUE)) install.packages("devtools")

if (!requireNamespace("BiocManager", quietly = TRUE)) install.packages("BiocManager")


devtools::install_github("furlan-lab/rcpparrayfire")
devtools::install_github("furlan-lab/viewmastR")

```

# Installation on the cluster (more relevant for Fred Hutch users)

## 1) ssh into rhino

## 2) Load modules and R environment in **terminal**
```
ml ArrayFire/3.8.1_Linux_x86_64_CUDA-11
ml R/4.2.0-foss-2021b
ml HarfBuzz/2.8.2-GCCcore-11.2.0
ml FriBidi/1.0.10-GCCcore-11.2.0

mkdir ~/dev

##cloning rcpp into dev folder, you could cd into another folder

cd ~/dev
git clone https://github.com/daqana/rcpparrayfire.git
export AF_PATH=/app/software/ArrayFire/3.8.1
R CMD INSTALL rcpparrayfire/ --configure-args="--with-arrayfire=/app/software/ArrayFire/3.8.1"
R
dyn.load('/app/software/ArrayFire/3.8.1/lib64/libaf.so.3')
library(RcppArrayFire)
library(devtools)
if (!requireNamespace("BiocManager", quietly = TRUE))
install.packages("BiocManager")

##replace /home/user with your Fred Hutch username!!!!!!

#BiocManager::install(version = "3.15", lib="/home/USERNAME/R/x86_64-pc-linux-gnu-library/4.2")
BiocManager::install(c('BiocGenerics', 'DelayedArray', 'DelayedMatrixStats',
                       'limma', 'lme4', 'S4Vectors', 'SingleCellExperiment',
                       'SummarizedExperiment', 'batchelor', 'Matrix.utils',
                       'HDF5Array', 'terra'))
BiocManager::install('leidenbase')
BiocManager::install('spdep')
BiocManager::install('ggrastr')
devtools::install_github('cole-trapnell-lab/monocle3', ref="develop")
install.packages('remotes')
remotes::install_github(repo = 'satijalab/seurat', ref = 'develop')
BiocManager::install('biomaRt', force = T)
devtools::install_github("furlan-lab/viewmastR")
```
## 3) Loading viewmastR in **rstudio-server**:
* Set up libraries / root directories as usual first
```
#version 11 cuda
dyn.load('/app/software/ArrayFire/3.8.1/lib64/libaf.so.3')
library(RcppArrayFire)
library(viewmastR)
```
