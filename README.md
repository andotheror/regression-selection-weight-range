# Regression Data Selection with Limited Weight Range

How much does reweighting help when least squares is trained on a small subset of the data? With d features, maximum leverage at most mu d/N over N rows, and positive weights whose ratio is at most D, the number of rows needed for small relative excess loss eps is of order d max(1, mu/D)/eps. The upper bound holds in expectation without looking at the labels, and the lower bound holds even when all labels are known. When the selector sees the labels and the budget n is large enough for the number of outputs, the optimal excess improves to order mu d/(D n), so a wide weight range can keep helping beyond the leverage bound. With unrestricted weights the worst-case excess is of order d/(n-d+1) for every budget n of at least d. The proofs combine matrix discrepancy, a lift that controls all residual correlations and partial interpolation by volume sampling.

Keywords: least squares, data selection, leverage scores, volume sampling, coresets

[Paper](main.pdf) | [Publication page](https://andotheror.github.io/p/regression-data-selection-with-limited-weight-range.html) | [DOI](https://doi.org/10.5281/zenodo.25644353) | [Archived PDF](main_old_20261224.pdf)
