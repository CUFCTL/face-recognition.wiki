Machine learning is the study of _learning algorithms_ that can _learn_ from and make _predictions_ on _data_. It is a sub-field of computer science, and it lies at the intersection of several fields including pattern recognition and artificial intelligence.

Our recognition system is essentially a combination of several machine learning algorithms that are well understood in the literature and are applicable to face recognition. Our system has two phases: _training_, in which the system performs _feature extraction_ on a training set, and _prediction_, in which the system performs _classification_ on a test set. For each of these phases we employ several algorithms:

#### Feature extraction
- Principal Component Analysis (PCA)
- Linear Discriminant Analysis (LDA)
- Independent Component Analysis (ICA)

#### Classification
- k-Nearest Neighbors (kNN)
- Naive Bayes classifier

To use our recognition system, you must provide a training set and a test set, and you must select a feature extractor and a classifier. Here we will describe the various algorithms of our face recognition system, including feature extraction, classification, and the operations of the model.

## Model

### Training

```
m: number of dimensions in each training vector
n: number of training vectors
X: matrix of training vectors in columns (m-by-n)
y: labels of training vectors (n-by-1)

model_train: (X, y) -> (a, W', P)
    mu = mean(X)               (m-by-1)
    X = X - mu * 1_N'          (m-by-n)

    W = feature(X, y)          (n-by-m)
    P = W' * X                 (n-by-n)
```

### Prediction

```
mu: mean of the training set (m-by-1)
W: matrix of features in columns (m-by-n)
P: matrix of projected training vectors in columns (n-by-n)
X_test: matrix of test vectors in columns (m-by-1)

model_predict: (mu, W, P, X_test) -> y_pred
    X_test = X_test - mu * 1_N        (m-by-n)
    P_test = W' * X_test              (n-by-1)

    y_pred = classifier(P, P_test)    (n-by-1)
```

## Feature extraction

### PCA

```
X: matrix of training vectors in columns (m-by-n)

PCA: X -> W_pca
    L = X' * X                  (n-by-n)

    L_eval = eigenvalues of L   (n-by-n)
    L_evec = eigenvectors of L  (n-by-n)

    W_pca = X * L_evec          (m-by-n)
```

### LDA

```
X: matrix of training vectors in columns (m-by-n)
y: labels of training vectors (n-by-1)
c: number of classes

LDA: (X, y, c) -> W_lda
    W_pca = PCA(X)                                                           (m-by-n)
    P_pca = W_pca' * X                                                       (n-by-n)

    U_i = mean of P_pca columns in class i                                   (n-by-1)
    u = mean(U_i)                                                            (n-by-1)

    S_b = sum((U_i - u) * (U_i - u)', 1:i:c)                                 (n-by-n)
    S_w = sum(sum((P_pca_j - U_i) * (P_pca_j - U_i)', j in class i), 1:i:c)  (n-by-n)

    W_fld = eigenvectors of (S_b, S_w)                                       (n-by-n)
    W_lda = W_pca * W_fld                                                    (n-by-m)
```

### ICA

```
X: matrix of training vectors in columns (m-by-n)

ICA: X -> W_ica
    W_z = inv(sqrtm(cov(X)))  (n-by-n)
    U = W_z * X               (n-by-n)

    W = fpica(U, W_z)         (n-by-n)

    W_ica = W * U             (n-by-n)
```

## Classification

### kNN

```
X: matrix of training vectors in columns (n-by-n)
y: labels of training vectors (n-by-1)
x_test: test vector (n-by-1)
k: number of nearest neighbors
dist: distance function (COS, L1, L2)

kNN: (X, y, x_test, k, dist) -> y_pred
    y_nearest = labels of k nearest neighbors of x_test
    y_pred = mode(y_nearest)
```

### Bayes

```
X: matrix of training vectors in columns (n-by-n)
y: labels of training vectors (n-by-1)
x_test: test vector(n-by-1)

bayes: (X, y, x_test) -> y_pred
    X_c_i = columns of X in class i
    U_i = mean of X columns in class i
    S_i = (X_c_i - U_i) * (X_c_i - U_i)'

    p_i = -1/2 * (x - U_i)' * S_i^-1 * (x - U_i)
    k = argmax(p)

    y_pred = y_k
```