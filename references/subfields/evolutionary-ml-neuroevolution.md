# Subfield Pack: Evolutionary Machine Learning, Feature Selection, NAS, LCS, and QD

Use this reference for manuscripts applying evolutionary computation to machine learning tasks—including evolutionary neural architecture search (`ENAS`/`NAS`), neuroevolution, evolutionary feature selection (`FS`), evolutionary clustering, learning classifier systems (`LCS`/`XCS`), and quality-diversity (`QD`) search.

## 1. Core Problem Framing

Evolutionary machine learning papers sit at the intersection of optimization and statistical learning: optimizing training loss alone is insufficient if the evolved model, architecture, or feature subset overfits. Every claim must keep **data splits (training, validation, test)** strictly separated, report **search cost** realistically (e.g., `GPU days`, training epochs, wrapper evaluations), and include relevant **non-evolutionary ML baselines** where appropriate.

## 2. Canonical Terminology

- **Neural Architecture Search & Neuroevolution:** `evolutionary neural architecture search (ENAS)`, `neural architecture search (NAS)`, `neuroevolution`, `topology and weight evolution (TWEANN / NEAT)`, `search space` (`cell-based`, `macro`, `micro`, `layer-based`), `variable-length encoding`, `skip connection`, `pooling layer`, `convolutional block`, `weight sharing`, `one-shot supernet`, `weight inheritance`, `surrogate / performance predictor`, `zero-cost proxy`, `early stopping`, `GPU days`, `FLOPs`, `number of parameters (Params)`, `inference latency` (literal hardware runtime).
- **Feature Selection & Classification:** `feature selection (FS)`, `feature subset`, `high-dimensional classification`, `irrelevant features`, `redundant features`, `feature interaction`, `filter`, `wrapper`, `embedded method`, `classification error rate`, `classification accuracy`, `balanced accuracy`, `F1-score`, `AUC`, `cross-validation` (`k-fold CV`), `class imbalance`, `parsimonious classifier`, `overfitting`, `generalization`.
- **Learning Classifier Systems & Quality Diversity:** `learning classifier system (LCS)`, `XCS`, `UCS`, `condition-action rule`, `match set`, `action set`, `prediction error`, `subsumption`; `quality-diversity (QD)`, `MAP-Elites`, `behavior descriptor / behavior space`, `archive coverage`, `QD-score`.

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `CIFAR-10`, `CIFAR-100`, `ImageNet`, `NAS-Bench-101`, `NAS-Bench-201`, `DARTS search space` (ENAS); `UCI` and `ASU` high-dimensional biological/microarray datasets (FS); `MNIST` / `Fashion-MNIST` / medical imaging datasets; standard `RL` / locomotion tasks (neuroevolution/QD).
- **Representative baselines:** `Regularized Evolution (AmoebaNet)`, `AE-CNN`, `NSGA-Net`, `DARTS`, `ENAS` (RL), `VGG`, `ResNet`, `DenseNet`; `KNN`, `SVM`, `RF`, `LASSO`, `mRMR`, `PSO-FS`, `NSGA-II-FS`; `XCS`, `MAP-Elites`.
- **Reporting metrics:** Held-out **test accuracy / error rate**, **number of selected features** (FS), **Params / FLOPs** and **search cost in GPU days** (ENAS), **QD-score / archive coverage** (QD), and **training/validation/test split protocol** (write `data-splitting procedure` or `k-fold cross-validation`, avoiding the banned word `protocol`).

## 4. Authentic Idioms and Collocations

- `search for compact CNN architectures that balance classification error and parameter count`
- `evaluate candidate feature subsets using k-fold cross-validation on the training set only`
- `report final accuracy on the held-out test set to prevent selection bias`
- `reduce architecture search cost from X to Y GPU days using a performance predictor`
- `remove irrelevant and redundant features in high-dimensional classification tasks`
- `maintain high-performing solutions across diverse cells in the behavior space`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Data leakage:** Evaluating candidate feature subsets or architectures on the test set during evolution invalidates generalization claims; verify and state clearly that the test set is touched only after evolution finishes.
- **Omitted search cost in ENAS:** Never claim an ENAS method is fast or lightweight without reporting `GPU days` (or total training epochs and hardware) alongside final model `Params`/`FLOPs`.
- **Accuracy on imbalanced data:** When datasets have severe class imbalance, raw accuracy can be misleading; preserve `balanced accuracy`, `macro-F1`, or `AUC` when supplied.
- **Tabular vs. real-training NAS:** Results on tabular benchmarks (`NAS-Bench-101/201`) measure search efficiency on a fixed query table and do not automatically demonstrate full end-to-end training cost on `ImageNet`; keep that boundary explicit.
