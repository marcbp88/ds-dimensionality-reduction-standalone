# Dimensionality Reduction

In this repo we will have a look at dimensionality reduction.

## Task

Please work in pairs through all the notebooks in this particular order:

1. [Principal Component Analysis](1_Principal_Component_Analysis.ipynb)
2. [t-SNE](2_t_SNE.ipynb)
3. [Throwback to SVM with Principal Component Analysis](3_Throwback_SVM_with_PCA.ipynb)

In the first notebook you will see a short hands-on introduction to the principal component analysis using a sample dataset. In the solution branch you will find one solution how the first notebook could look like. In the second notebook you will find an introduction to a second dimensionality reduction algorithm: t-Distributed Stochastic Neighbor Embedding (t-SNE). And in the third notebook is a little throwback to the Support Vector Machines with an implementation of the PCA.

## Environment

In order to create the environment for this repo you can either use `make setup` or use the [requirements](requirements.txt) file in this repo:

```BASH
pyenv local 3.11.3
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```
