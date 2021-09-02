# Dimensionality Reduction

In this repo we will have a look at dimensionality reduction.

## Task

Please work in pairs through all the notebooks in this particular order:

1. [Principal Component Analysis](1_Principal_Component_Analysis.ipynb)
2. [SOLUTION to Principal Component Analysis](2_Principal_Component_Analysis_SOLUTION.ipynb)
3. [t-SNE](3_t_SNE.ipynb)
4. [Throwback to SVM with Principal Component Analysis](4_Throwback_SVM_with_PCA.ipynb)

In the first notebook you will see a short hands-on introduction to the principal component analysis using a sample dataset. In the second notebook you will find one solution how the first notebook could look like. In the third notebook you will find an introduction to a second dimensionality reduction algorithm: t-Distributed Stochastic Neighbor Embedding (t-SNE). And in the fourth notebook you will a little throwback to the Support Vector Machines with an implementation of the PCA.

## Environment

Use the [requirements](requirements.txt) file in this repo to create a new environment.

```BASH
pyenv local 3.8.5
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```