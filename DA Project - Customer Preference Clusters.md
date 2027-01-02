---
Date: 2026-12-23
MOCs:
  - "[[Index.base]]"
  - "[[ORRA MENTION IN 3A - PROJECT]]"
  - "[[DA - Decision Aid]]"
aliases:
Cover:
Description: "Index of the group project of Decision Aid (DA), which finds clusters of customers and one UTA value function per cluster from observed choices: its brief, the order of the work, our models and our own documents."
Private:
Favorite:
---
The brief and its sources are in [[DA Project - Brief]].
The rules of the project, with its grading, dates and my group, are in [[Practical Information for DA]].


# WHERE TO BEGIN

> [!todo] Proposed Order of Work
> A proposal of [[23 12 2026]], which does not come from the brief.
>
> - [ ] Ask for the free academic licence of Gurobi, each member. It works for me.
> - [ ] Review the UTA exercise of the course and its notebook.
> - [x] Have the program solved before the second work session. Done on [[28 12 2026]], with the heuristic and the cars.
> - [ ] Review the first version of the code and of the report, the three of us.
> - [x] Put the code in a repository, because the script of the teachers clones it. It is a public fork: https://github.com/osmaza17/orra-dm-2026-27
> - [ ] Prepare the report and the slides in the week of the exam, which is also the week of the defence.


# OUR MODELS

> [!example] The Three Steps
> The first version of [[28 12 2026]], which the group has not reviewed. The explanation and the numbers are in the report.
>
> - [ ] The program: it minimises the sum of the errors $\sigma_j$, with a binary $z_{jk}$ that assigns each pair to a cluster. It solves all of `dataset_4` in seconds and explains 100 % of the pairs, with a Rand index of 0.998. It starts from the solution of the heuristic, and so it reaches 16 000 pairs of `dataset_10`.
> - [ ] The minimum advantage: we recommend $\epsilon=0.001$, the largest value that we tried for which Gurobi finds an error of 0 in one minute.
> - [ ] The heuristic: the same UTA functions, fitted together with a smooth objective in which one good cluster is enough. It explains 99.9 % of the unseen pairs of `dataset_10` in less than 20 seconds, with a Rand index of 0.971.
> - [ ] The cars: two clusters, one open to new fuels and one of practical buyers. They describe the choices, but they do not prove that two groups exist: with the position of each car in the list as a criterion, a second cluster predicts nothing more.

> [!warning] To Remember for the Defence
> - [ ] The explained pairs are misleading with noisy data: on the cars, from two clusters on, random choices reach a higher share than the real ones.
> - [ ] The classic mixture of probabilities fails on `dataset_4`, because its two clusters disagree on almost every pair of the file.
> - [ ] The file of the cars has the names of the methanol and the electric cars the wrong way round. We correct it, and with the correction the published results of McFadden and Train come out.


# OUR DOCUMENTS

> [!success] Reports of the Group
> - [ ] [[DA Project Report.pdf]] **(9 pages)**: How the project works in detail and its results: the program, the choice of $\epsilon$, the heuristic, the cars and the limits. It is also the base of the report that we deliver. Its LaTeX source is [[DA Project Report.tex]], and the group edits it in the [Overleaf project](https://www.overleaf.com/project/6b38958273ad676e772452ea).
> - [ ] [[DA Project Roadmap.pdf]] **(5 pages)**: The whole project by objectives: eight phases with their subphases, the progress of each one in a bar, what it gave or what it needs, and a Gantt, what is needed to call it finished and the open decisions. Its LaTeX source is [[DA Project Roadmap.tex]].

> [!info] The Folder `Code`
> - [ ] It has the structure of the repository of the course, and it is what we deliver. Its `README.md` gives the commands.
> - [ ] `python/models.py` has our two classes, and `python/cars.py` reads the car choices.
> - [ ] `evaluation.py` is the script of the teachers, unchanged.
> - [ ] `test_models.py` is a quick check, and `experiments.py` writes the numbers of every table and figure of the report to `results`.
