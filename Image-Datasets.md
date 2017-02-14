Face databases are widely available on the Internet. Below are some sites to explore:
- http://web.mit.edu/emeyers/www/face_databases.html
- http://face-rec.org/databases/

Feel free to experiment with datasets. Our testing script has only been used with the ORL database, so it might not work with others, but it should be little trouble to adjust the script and/or the dataset to work with each other.

The face recognition system supports [PGM and PPM images](https://en.wikipedia.org/wiki/Netpbm_format), so if you are testing a new dataset which stores images in a different format, you will need to convert them first. We have a script to batch convert directories of images with ImageMagick:
```
./scripts/convert-images.sh [src-folder] [dst-folder] jpeg ppm
```

### FERET database

TODO

### MNIST database

TODO

### ORL database

```
./scripts/get_orl.sh
./scripts/create-orl.py -p datasets/orl_faces/ -s [samples]
```

### Yale Face Database

```
./scripts/get_yale.sh
./scripts/create-yale.py -p datasets/yalefaces/ -s [samples]
```

### Yale Face Database B

TODO