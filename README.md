# MNIST Clustering Benchmark with PCA and Classical Unsupervised Learning Methods

This project presents a comparative study of unsupervised clustering algorithms applied to the MNIST handwritten digits dataset, with a focus on the impact of dimensionality reduction using Principal Component Analysis (PCA).

The objective is to evaluate clustering performance, scalability, and robustness across different methods and parameter settings.

---

## 📌 Overview

Clustering high-dimensional data is challenging due to noise, redundancy, and computational cost.
This project investigates how PCA can improve clustering effectiveness and efficiency on image data.

The following clustering paradigms are compared:

* **Gaussian Mixture Model (GMM)** with diagonal covariance (implemented from scratch)
* **Mean Shift** (density-based clustering)
* **Normalized Cut (Spectral Clustering)** (graph-based clustering)

All methods are evaluated on a subset of **10,000 MNIST images**.

---

## ⚙️ Methods

### 1. Dimensionality Reduction

* **Principal Component Analysis (PCA)**
* Dimensionality varied from low (2–5) to high (up to 200 components)

---

### 2. Clustering Algorithms

#### Gaussian Mixture Model (GMM)

* Diagonal covariance assumption
* Implemented using Expectation–Maximization (EM)
* Number of clusters ( k \in [5, 15] )

#### Mean Shift

* Non-parametric, density-based clustering
* No predefined number of clusters
* Sensitive to bandwidth parameter

#### Normalized Cut (Spectral Clustering)

* Graph-based clustering using k-NN similarity graph
* Spectral embedding + k-means
* Number of clusters ( k \in [5, 15] )

---

## 🧪 Experimental Setup

* Dataset: MNIST (subset of 10,000 samples)
* Input: flattened 784-dimensional vectors
* Preprocessing:

  * PCA transformation
* Evaluation metric:

  * **Rand Index (RI)** (agreement with ground-truth labels)
* Performance metrics:

  * Clustering accuracy (RI)
  * Training time

---

## 📊 Key Results

### Main Findings

* **Moderate PCA dimensions (≈ 20–50)** provide the best trade-off between accuracy and efficiency
* **Normalized Cut** achieved the highest clustering accuracy (RI ≈ 0.93)
* **GMM** provided strong performance with significantly lower computational cost
* **Mean Shift** showed high sensitivity to bandwidth and dimensionality
* Increasing PCA dimensions beyond a certain point yields **diminishing returns**

---

### Performance Comparison

| Method         | Accuracy (RI) | Efficiency  | Notes                    |
| -------------- | ------------- | ----------- | ------------------------ |
| Normalized Cut | ⭐ Highest     | Low         | Best accuracy, expensive |
| GMM (Diagonal) | High          | ⭐ Efficient | Best trade-off           |
| Mean Shift     | Variable      | Low         | Sensitive to parameters  |

---

## 📈 Results Visualization

### GMM Performance vs PCA

![GMM RI](results/plots/fig_gmm_ri_vs_pca.png)

### Spectral Clustering Performance

![NCut RI](results/plots/fig_ncut_ri_vs_pca.png)

### Mean Shift Behavior

![Mean Shift RI](results/plots/fig_meanshift_ri_vs_pca.png)

### Accuracy vs Efficiency Trade-off

![Comparison](results/plots/accuracy_efficiency.png)

---

## 🚀 How to Run

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Open the notebook:

```bash
notebooks/mnist_clustering_benchmark.ipynb
```

3. Run all cells to reproduce experiments and plots.

---

## 📁 Project Structure

```text
mnist-clustering-benchmark/
├── notebooks/
│   └── mnist_clustering_benchmark.ipynb
├── results/
│   ├── plots/
│   ├── tables/
│   └── assignments/
├── report/
│   └── mnist_clustering_report.pdf
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🎯 Why This Project Matters

This project demonstrates:

* Unsupervised learning and clustering techniques
* Dimensionality reduction with PCA
* Implementation of probabilistic models (GMM from scratch)
* Comparative evaluation of clustering paradigms
* Trade-off analysis between accuracy and computational cost
* Practical challenges in high-dimensional data analysis

---

## 📄 Report

The full detailed analysis is available in:

```text
report/mnist_clustering_report.pdf
```

---

## ⚠️ Notes

* The dataset is not included in the repository.
* MNIST can be automatically downloaded using `sklearn.datasets.fetch_openml`.

---

## 👤 Author

Michael Mogos Birhanu
MSc in Artificial Intelligence and Data Engineering
Ca' Foscari University of Venice
