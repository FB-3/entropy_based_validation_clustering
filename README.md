# Entropy-based Validation for Probabilistic Clustering

This project aims to verify (under specific conditions) if entropy-based measures provide information about clustering quality and the choice of the number $K$ of clusters, comparing them with traditional internal criteria and probabilistic model selection criteria.

## 🌐 Creating Python environment

Proceed creating a new `conda` environment (recommended) to run all experiments / notebooks in this repository. 

```bash
conda create --name evpc python=3.11.*

conda activate evpc

conda config --append channels conda-forge

conda install --file requirements.txt -y
```

> [!CAUTION]
> Make sure this environment is selected as active in your IDE (e.g. JupyterLab, VSCode or PyCharm).

![JupyterLab GUI](figures/jupyterlab.png)

## 📁 Project Structure

```
project
├── data			       # Data folder
│ 	├── .csv
│ 	└── .csv
├── figures			       # Image folder
│ 	├── experiment-1
│ 	│ 	└── .png
│ 	├── experiment-2
│ 	│ 	└── .png
│ 	├── experiment-3
│ 	│ 	└── .png
│ 	├── experiment-4
│ 	│ 	└── .png
│ 	├── experiment-5
│ 	│ 	└── .png
│ 	├── .png
│ 	├── gmm_clusters.png
│ 	└── jupyterlab.png
├── notebook
│ 	├── case_study.ipynb    # Case study code
│ 	└── case_study.pdf
├── style                   # Myst style folder 
│ 	├── image.css
│ 	└── myst.yaml
├── .gitignore		
├── request.pdf		        # Case study request
├── requirements.txt        # Conda installation file
└── README.md

```

## ❓ Research Questions

Each section of the project aims to answer to a different question, ranging from the analysis of individual entropies to the comparison of different entropy-based metrics.

> *Which statistics of the distribution of assignment entropies are most informative?*

To answer this question, we studied three different statistical measures - mean, median and interquartile range - of entropy and how a lower value might correspond to the correct number of generative components of the Gaussian Mixture.