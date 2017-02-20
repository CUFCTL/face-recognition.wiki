Face databases are widely available on the Internet. Below are some sites to explore:
- http://web.mit.edu/emeyers/www/face_databases.html
- http://face-rec.org/databases/

Feel free to experiment with datasets. Our testing script has only been used with the ORL database, so it might not work with others, but it should be little trouble to adjust the script and/or the dataset to work with each other.

The face recognition system supports [PGM and PPM images](https://en.wikipedia.org/wiki/Netpbm_format), so if you are testing a new dataset which stores images in a different format, you will need to convert them first. We have a script to batch convert directories of images with ImageMagick:
```
./scripts/convert-images.sh [src-folder] [dst-folder] jpeg ppm
```

Also note that when using `./scripts/create-sets.py`, you don't have to specify the training samples and test samples; you can just specify one and the script will infer the other!

### FERET database

TODO

### MNIST database

_Note: MNIST contains a very large number of images (70,000), although the images are very small (28 x 28). You may have to limit the training set to no more than a few thousand images to prevent the system from using too much memory during training time._

```
./scripts/get_mnist.py
./scripts/create-sets.py -d mnist -t [train-samples] -r [test-samples]
```

### ORL database

```
./scripts/get_orl.sh
./scripts/create-sets.py -d orl -t [train-samples] -r [test-samples]
```

### Yale Face Database

```
./scripts/get_yale.sh
./scripts/create-sets.py -d yale -t [train-samples] -r [test-samples]
```

### Yale Face Database B

TODO