This page describes all kinds of experiments that you can run with the recognition system. These experiments are generally centered around tuning or comparing various aspects of the project, such as hyperparameters, datasets, and architectures.

## Algorithms

The face recognition system can train with PCA, LDA, or ICA, so we can compare these algorithms across several metrics, including training time, recognition time, and accuracy.

Below is an example table for comparing PCA, LDA, and ICA. Note that in this example the dataset and hyperparameters are fixed, so they should be specified along with the results.

|     | Train (s) | Rec (s) | Accuracy (%) |
|-----|-----------|---------|--------------|
| PCA |           |         |              |
| LDA |           |         |              |
| ICA |           |         |              |

## Hyperparameters

Each algorithm (PCA, LDA, ICA, kNN) has hyperparameters associated with it. Some notable parameters include `pca_n1`, `lda_n1` and `lda_n2`, `ica_n1` and `ica_n2`, and `knn_k`. These parameters and others typically have trade-offs associated with them, so for each hyperparameter we should test the system across a range of values and compare metrics such as training time, recognition time, and accuracy.

Below is an example table for tuning `pca_n1`. Note that in this example, the dataset and the other hyperparameters are fixed, so they should be specified along with the results.

| pca_n1 | Train (s) | Rec (s) | Accuracy (%) |
|--------|-----------|---------|--------------|
|    100 |           |         |              |
|     50 |           |         |              |
|     20 |           |         |              |
|     10 |           |         |              |


## Datasets

One way to demonstrate the robustness of a face recognition system is to show that it performs well with several (good) datasets.

Below is an example table for showing the performance and accuracy of ICA across several datasets. Note that with this example, the algorithm (ICA) and hyperparameters are fixed, so they should be specified along with the results.

|       | Train (s) | Rec (s) | Accuracy (%) |
|-------|-----------|---------|--------------|
| FERET |           |         |              |
| MNIST |           |         |              |
| ORL   |           |         |              |
| Yale  |           |         |              |

## Training/Test Set Sizes

Related to testing several datasets is testing several different partitions of a dataset. The partition of a dataset refers to how the dataset is "partitioned" into a training set and a test set. For example, a 90/10 partition means that 90% of the images are in the training set and 10% of the images are in the test set.

Below is an example table for showing the accuracy of LDA across several partitions of the ORL dataset. Note that with this example, the algorithm (LDA), dataset (ORL), and hyperparameters are fixed, so they should be specified along with the results.

| Partition | Accuracy (%) |
|-----------|--------------|
| 90/10     |              |
| 80/20     |              |
| 70/30     |              |
| 60/40     |              |
| 50/50     |              |

## Architectures

The face recognition system will support both CPUs and GPUs, so we should compare the performance of the two for PCA, LDA, and ICA.

Below is an example table for comparing architectures across each algorithm. Note that with this example, the dataset and hyperparameters are fixed, so they should be specified along with the results.

|     | CPU / Train (s) | CPU / Rec (s) | GPU / Train (s) | GPU / Rec (s) |
|-----|-----------------|---------------|-----------------|---------------|
| PCA |                 |               |                 |               |
| LDA |                 |               |                 |               |
| ICA |                 |               |                 |               |