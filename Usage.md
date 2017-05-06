This page describes the various ways to use the face recognition system. You can use the `./face-rec` executable directly, or you can use one of our scripts which can run automated tests on `./face-rec`. With either method, you can run the command without any arguments to view all of the options. Other tools and useful techniques are also described here.

The examples below use the ORL database, which you can set up with `./scripts/get_orl.sh`. See [Image Datasets](./Image-Datasets) for more information.

## Basic Usage

To train and test the system with PCA and a 70/30 dataset partition:
```
./scripts/create-sets.py -d orl -t 70 -r 30
./face-rec --train train_images --test test_images --pca --loglevel=2
```

To run the MATLAB code with PCA:
```
./scripts/create-sets.py -d orl -t 70 -r 30
matlab -nojvm -nodisplay -nosplash
> cd MATLAB
> face_rec('../train_images', '../test_images', true, false, false, true)
> quit
```

## Repeated Random Validation

To train and test the system 5 items with PCA and 70/30 dataset partitions:
```
./scripts/cross-validate.py -d orl -t 70 -r 30 -i 5 -- --pca
```

Notice that arguments for `./face-rec` must be placed after a `--`. You can supply any valid arguments for `./face-rec in this way:
```
./scripts/cross-validate.py -d orl -t 70 -r 30 -i 5 -- --pca --pca_n1=20 --loglevel=2
```

## Face Cropping

The `face-crop` tool takes an image, detects each face in the image, and saves each face as a cropped image. This tool can be used to significantly expedite the process of creating images that are acceptable to run through the face recognition system. Cropping images in this manner should reduce the amount of noise around the face and increase the accuracy of recognition.

To run `face-crop` on an image:
```
cd scripts/face-crop/
python crop.py [input-image]
```

The cropped images are saved in a new directory called `[input-image]_cropped`.

## Debugging Tools

### Profiling

To generate profiling information with `gprof`:
```
make DEBUG=1
./face-rec [options]
gprof ./face-rec > [logfile]
```

The log file will have a table of functions and how much time they took up, as well as a call graph.

### GPU Monitoring

To view GPU metrics (power, memory, processes, etc.) in real-time:
```
watch nvidia-smi
```