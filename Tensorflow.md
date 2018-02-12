Since we'll be using Tensorflow to look into deep learning methods for face detection / recognition, here are some instructions for using Tensorflow.

## Ubuntu

On your own machine, you can install Tensorflow easily with `pip`:
```
pip install tensorflow-gpu==1.3.0
```

## Palmetto

On Palmetto the easiest way to use Tensorflow is with an Anaconda virtual environment. To setup the virtual environment and install Tensorflow:
```
module add anaconda3/4.3.0
conda create -n [env-name] python=2.7
conda install -n [env-name] tensorflow-gpu=1.3.0
```

And to use Tensorflow:
```
# login to a GPU node (something like this)
qsub -I -l select=1:ncpus=8:mem=8gb:ngpus=1:gpu_model=k40,walltime=02:00:00

# enable the environment that you created
source activate [env-name]

# start a Python shell and try to import tensorflow
# if everything is working, it will import with no problems
python
>>> import tensorflow as tf

# to disable your environment when you're done
source deactivate
```