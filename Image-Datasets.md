Face databases are widely available on the Internet. Below are some sites to explore:
- http://web.mit.edu/emeyers/www/face_databases.html
- http://face-rec.org/databases/

Feel free to experiment with datasets. Our testing script has only been used with the ORL database, so it might not work with others, but it should be little trouble to adjust the script and/or the dataset to work with each other.

The face recognition system supports [PGM and PPM images](https://en.wikipedia.org/wiki/Netpbm_format), so you will have to convert datasets of any other image format to PGM or PPM. We have a script to batch convert directories of images with ImageMagick:
```
./scripts/convert-images.sh [src-folder] [dst-folder] jpeg ppm
```

### FERET database

TODO

### MNIST database

TODO

### ORL database

Site: http://www.cl.cam.ac.uk/research/dtg/attarchive/facedatabase.html
```
wget http://www.cl.cam.ac.uk/Research/DTG/attarchive/pub/data/att_faces.tar.Z
tar -xvzf att_faces.tar.Z
rm orl_faces/README
```

### Yale face database

TODO