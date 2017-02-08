This page describes all kinds of experiments that you can run with the recognition system. These experiments are generally centered around tuning or comparing various aspects of the project, such as hyperparameters, datasets, and architectures.

## Algorithms

The face recognition system can train with PCA, LDA, or ICA, so we can compare these algorithms across several metrics, including training time, recognition time, and accuracy.

## Hyperparameters

Each algorithm (PCA, LDA, ICA, kNN) has hyperparameters associated with it. Some notable parameters include `pca_n1`, `lda_n1` and `lda_n2`, `ica_num_ic`, and `knn_k`. These parameters and others typically have trade-offs associated with them, so for each hyperparameter we should test the system across a range of values and compare metrics such as training time, recognition time, and accuracy.

Here is an example table for tuning `pca_n1`:

| pca_n1 | Training Time (s) | Recognition Time (s) | Accuracy (%) |
|--------|-------------------|----------------------|--------------|
|    100 |                   |                      |              |
|     50 |                   |                      |              |
|     20 |                   |                      |              |
|     10 |                   |                      |              |


## Datasets

TODO

## Architectures

The face recognition system will support both CPUs and GPUs, so we should compare the performance of the two for PCA, LDA, and ICA.

### CPU

TODO

### GPU

TODO