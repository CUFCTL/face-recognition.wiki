This page describes the various ways to use the face recognition system. You can use the `./face-rec` executable directly, or you can use one of our scripts which can run automated tests on `./face-rec`. With either method, you can run the command without any arguments to view all of the options. Other tools and useful techniques are also described here.

The examples below use the ORL database, which you can set up with `./scripts/get_orl.sh`. See [Image Datasets](./Image-Datasets) for more information.

## Basic Usage

To train and test the system with PCA:
```
./scripts/create-sets.py -d orl -t 90 -r 10
./face-rec --train train_images --test test_images --pca --loglevel=2
```

## Repeated Testing

To run an automated test using PCA with 3 random samples removed from each class and 10 iterations:
```
./scripts/cross-validate.py --run-c -d orl -t 70 -r 30 -i 10 --pca
```

To run the same test on the MATLAB code:
```
./scripts/cross-validate.py --run-matlab -d orl -t 70 -r 30 -i 10 --pca
```

You can run the C code and MATLAB code at the same time by specifying both options, which is a good way to compare the two implementations with the same inputs.

You can also supply arguments for the C code with this script, but you must first add a `--` like so:
```
./scripts/cross-validate.py --run-c -d orl -t 70 -r 30 -i 10 --pca -- --pca_n1=20
```

## Face Cropping

The `face-crop` tool takes an image, detects each face in the image, and saves each face as a cropped image. This tool can be used to significantly expedite the process of creating images that are acceptable to run through the face recognition system. Cropping images in this manner should reduce the amount of noise around the face and increase the accuracy of recognition.

To run `face-crop` on an image:
```
cd scripts/face-crop/
python crop.py [input-image]
```

The cropped images are saved in a new directory called `[input-image]_cropped`.

## Profiling

To generate profiling information with `gprof`:
```
./face-rec [options]
gprof ./face-rec > [logfile]
```

The log file will have a table of functions and how much time they took up, as well as a call graph.