Our recognition system is essentially a combination of several algorithms that have proven to be effective in the application of face recognition. We currently employ three feature extraction algorithms (PCA, LDA, ICA) and one classification algorithm (kNN). Here we will try to describe each algorithm in pseudo-code.

### Training

```
m: number of dimensions per image
n: number of images
X: matrix of training images in columns (m-by-n)

train: X -> (a, W', P)
    a = mean(X)                    (m-by-1)
    X = X - a * 1_N'               (m-by-n)

    W_pca = PCA(X)                 (n-by-m)
    P_pca = W_pca' * X             (n-by-n)

    W_lda = LDA(W_pca, P_pca)      (n-by-m)
    P_lda = W_lda' * X             (n-by-n)

    W_ica = ICA(W_pca, P_pca)      (n-by-m)
    P_ica = W_ica' * X             (n-by-n)
```

### Recognition

```
a: mean image from training set (m-by-1)
W: matrix of features in columns (m-by-n)
P: matrix of projected images in columns (n-by-n)
X_test: matrix of test images in columns (m-by-1)

recognize: X_test -> P_match
    X_test = X_test - a * 1_N   (m-by-n)

    P_test = W' * X_test        (n-by-1)
    P_match = kNN(P, P_test)    (n-by-1)
```

### PCA

```
X: matrix of training images in columns (m-by-n)

PCA: X -> (L_eval, W_pca)
    L = X' * X                  (n-by-n)

    L_eval = eigenvalues of L   (n-by-n)
    L_evec = eigenvectors of L  (n-by-n)

    W_pca = X * L_evec          (m-by-n)
```

### LDA

```
W_pca: matrix of PCA features in columns (m-by-n)
P_pca: matrix of projected images in columns (n-by-n)
c: number of classes

LDA: (W_pca, P_pca, c) -> W_lda
    U_i = mean of P_pca columns in class i                                   (n-by-1)
    u = mean(U_i)                                                            (n-by-1)

    S_b = sum((U_i - u) * (U_i - u)', 1:i:c)                                 (n-by-n)
    S_w = sum(sum((P_pca_j - U_i) * (P_pca_j - U_i)', j in class i), 1:i:c)  (n-by-n)

    W_fld = eigenvectors of (S_b, S_w)                                       (n-by-n)
    W_lda = W_pca * W_fld                                                    (n-by-m)
```

### ICA (in progress)

```
X: matrix of training images in columns (m-by-n)

ICA: X -> W_ica
    W_z = inv(sqrtm(cov(X)))  (n-by-n)
    X_sph = W_z * X           (n-by-n)

    W = fpica(X_sph, W_z)     (n-by-n)

    W_ica = W * X_sph         (n-by-n)
```

### kNN (in progress)

```
X: matrix of images in columns (n-by-n)
Y: row vector of image labels (1-by-n)
x_test: test image (n-by-1)
k: number of nearest neighbors
dist: distance function (COS, L1, L2)

kNN: (X, Y, x_test, k, dist) -> y_pred
    Y_nearest = labels of k nearest neighbors of x_test
    y_pred = mode(Y_nearest)
```