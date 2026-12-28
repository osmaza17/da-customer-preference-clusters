---
Date: 2026-12-23
MOCs:
  - "[[ORRA MENTION IN 3A - PROJECT]]"
  - "[[DA - Decision Aid]]"
  - "[[DA Project - Customer Preference Clusters]]"
aliases:
Cover:
Description: "Brief of the group project of Decision Aid (DA), explained, with its sources: the starter code and the course material."
Private:
Favorite:
---
The original brief is [[DA Project - Clustering and Modeling Customer Preferences.pdf]], by Vincent Auriau and Vincent Mousseau.


# THE PROBLEM
We have a list of choices. A customer saw two products, $x$ and $y$, and preferred $x$. Each product is described by criteria, such as its price or its speed. We do not know who chose, nor how many kinds of customer there are.

We have to find two things at once:[^1]
- [ ] The clusters of customers, so that those with similar decisions are together.
- [ ] The decision function of each cluster, which ranks all the products and explains what that cluster values.

The motivation is retail. A supermarket knows the products and the receipts, but very little about its customers, and it needs their preferences to choose the assortment of its shelves.[^2]


# THE FORMULATION
The input is $K$ clusters, $n$ criteria, $L$ linear pieces per criterion and $P$ pairs $(x^{(j)},y^{(j)})$, where $x^{(j)}$ is the preferred product.[^3]

The decision function of cluster $k$ is a UTA model, the sum of one piecewise linear function per criterion:

$$u_k(x)=\sum_{i=1}^{n}u_i^k(x_i)$$

Each pair $j$ must be explained by at least one cluster $k$:

$$u_k(x^{(j)})>u_k(y^{(j)})$$

A linear program does not admit a strict inequality, so the brief uses a minimum advantage $\epsilon$.


# THE THREE STEPS
- [ ] **Write the mixed-integer program** that finds the clusters and their functions at once, with its variables, its constraints, its objective and the notation of the brief.[^4]
- [ ] **Code it and solve it** in Python, in the class `TwoClustersMIP`, on `dataset_4`, which has $K=2$, $n=4$ and $L=5$. Then compare several values of $\epsilon$, interpret the results and recommend one.[^5]
- [ ] **Design a heuristic** that handles thousands of pairs in a reasonable time, because the program does not scale. It goes in the class `HeuristicModel`, and it is applied to a dataset of choices among six cars, whose results we analyse. The method is free, and an interpretable solution is appreciated.[^5]


# THE DELIVERABLES
- [ ] An oral presentation.
- [ ] A report with the results and the reasoning, also with the models that did not work if they are interesting. It states clearly the variables, the constraints and the objective of the program.
- [ ] The Python code, well organised, documented and easy to run, in a repository or in a file archive. The extra libraries go in `config/env.yml`.
- [ ] A working `evaluation.py`, because the teachers run it with other datasets that they do not give us.[^6]

The brief gives no deadline for the report or for the code. The dates that we know are in [[Practical Information for DA]].


# THE METRICS
- [ ] Explained pairs: the share of pairs that at least one cluster explains.
- [ ] Clustering intersection: how well the clusters match the real ones.[^7]

The brief encourages us to add our own metrics and to show plots of the data and of the results.


# SOURCES

## Starter Code
It is the public repository [MICS-Lab/orra-dm-2026-27](https://github.com/MICS-Lab/orra-dm-2026-27), read on [[23 12 2026]] at commit `d66e9a7`.
- [ ] `python/models.py`: the two classes to fill, their base class and a random example model.
- [ ] `python/data.py` and `python/metrics.py`: the data loader and the two metrics.
- [ ] `evaluation.py`: the script that the teachers run.
- [ ] `notebooks/example.ipynb`: how to use the code, with a useful plot of the clusters.
- [ ] `notebooks/loading_cars_data.ipynb`: how to load the car choices from the package `choice-learn`, with the meaning of each column.
- [ ] `data/dataset_4`: 2000 pairs, 4 criteria and 2 clusters of 1000 pairs.
- [ ] `data/dataset_10`: 40 002 pairs, 10 criteria and 3 clusters of 13 334 pairs.
- [ ] `config/env.yml`: the environment, with Python 3.12 and Gurobi 11.0.0.


## Where the Code and the Brief Differ
- [ ] The script creates the heuristic with `HeuristicModel(n_clusters=3)`, and the starter class does not accept that argument.
- [ ] The script tests the heuristic on `dataset_10`, and not on the cars. It trains on 80 % of the pairs and tests on the other 20 %.
- [ ] The command needs the path of the data: `python evaluation.py data`.
- [ ] The real names are `python/models.py` and `TwoClustersMIP`. The brief also writes `model.py` and `TwoClusterMIP`.
- [ ] The brief gives 400 pairs for `dataset_4`, and the file has 2000.
- [ ] The code computes the clustering intersection as the Rand index, which does not depend on how the clusters are numbered. The formula of the brief does.
- [ ] `predict_preference` returns 1 when the cluster prefers `X`, and the example notebook reads it the other way round. The metric `PairsExplained` is right.
- [ ] The environment pins Mac packages, such as `appnope`, so it does not install as it is on Windows.
- [ ] The brief asks for `git lfs`, but a normal clone already brings the datasets.


## Course Material
- [ ] [[DA Exercise UTA - Additive Utilities.pdf]]: the linear program that infers piecewise linear value functions from a ranking, with its solution. The program of the project extends it to several clusters.
- [ ] [[DA Exercise UTA - Notebook.ipynb]]: the same exercise in Python with Gurobi.
- [ ] [[DA Slides - Multicriteria Decision Models Based on a Synthesis Criterion.pdf]]: the class on additive value functions and UTA.
- [ ] [[DA Assessing a Set of Additive Utility Functions, the UTA Method - Jacquet-Lagrèze and Siskos.pdf]]: the original article on UTA, which the repository also cites.
- [ ] [[DA Learning the Parameters of a Multiple Criteria Sorting Method - Leroy, Mousseau and Pirlot.pdf]]: learning the parameters of MR-Sort, another model, with mathematical programming. Edunao no longer links it.


## Tools
- [ ] Gurobi, which the brief recommends, with its free academic licence, or OR-Tools, which is open source.[^8]

___

___

[^1]: [[DA Project - Clustering and Modeling Customer Preferences.pdf]], page 1, section 3.1.
[^2]: [[DA Project - Clustering and Modeling Customer Preferences.pdf]], page 1, sections 2 and 3.1.
[^3]: [[DA Project - Clustering and Modeling Customer Preferences.pdf]], section 4.1.
[^4]: [[DA Project - Clustering and Modeling Customer Preferences.pdf]], page 2, «First step».
[^5]: [[DA Project - Clustering and Modeling Customer Preferences.pdf]], page 3, «Second step» and «Third step».
[^6]: [[DA Project - Clustering and Modeling Customer Preferences.pdf]], sections 5.2 and 5.3.
[^7]: [[DA Project - Clustering and Modeling Customer Preferences.pdf]], page 4, section 5.4.
[^8]: [[DA Project - Clustering and Modeling Customer Preferences.pdf]], page 4, «Final Tips & Tricks».
