Once you have cloned the repo, you will need to set up dependencies. At minimum, you must install OpenBLAS in order to run the recognition system on a CPU.

_Note_: when building with `make` it is often beneficial to do `make -j [num-jobs]` and set `[num-jobs]` to the number of processor cores on your system.

## Ubuntu

Ubuntu (or some other Linux distribution) is the easiest and most recommended OS to use for this project. If you don't have an Ubuntu installation, you have three major options: (1) set up a dual-boot, (2) set up a virtual box, or (3) use a remote Linux machine (such as the Palmetto cluster) through SSH.

On Ubuntu, you can install several dependencies through `apt-get`:
```
sudo apt-get install gcc gfortran git
```

#### CUDA

The CUDA Toolkit can be downloaded [here](https://developer.nvidia.com/cuda-downloads).

#### OpenBLAS

To install OpenBLAS:

```
cd face-recognition
cd ..
wget http://github.com/xianyi/OpenBLAS/archive/v0.2.19.tar.gz -O OpenBLAS-0.2.19.tar.gz
tar -xvf OpenBLAS-0.2.19.tar.gz

cd OpenBLAS-0.2.19
cp lapack-netlib/make.inc.example lapack-netlib/make.inc
make -j [num-jobs] NO_LAPACK=0
make install PREFIX=.
```

You also need to append your OpenBLAS path to `LD_LIBRARY_PATH`:
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:../OpenBLAS-0.2.19/lib
```

At this point you should be able to build and run `face-rec` for CPU.

#### MAGMA

In order to build `face-rec` for GPU, your system should have a CUDA-enabled GPU, and you should have the CUDA toolkit installed. MAGMA sets the default location of CUDA toolkit to `/usr/local/cuda`, but it may be different on your system. You must also build OpenBLAS first.

To install MAGMA:

```
cd face-recognition
cd ..
wget http://icl.cs.utk.edu/projectsfiles/magma/downloads/magma-2.2.0.tar.gz
tar -xvf magma-2.2.0.tar.gz

cd magma-2.2.0
cp make.inc-examples/make.inc.openblas make.inc

# set OPENBLASDIR and CUDADIR according to your configuration
export OPENBLASDIR=../OpenBLAS-0.2.19
export CUDADIR=/usr/local/cuda

make -j [num-jobs]
make install PREFIX=.
```

You also need to append your MAGMA path to `LD_LIBRARY_PATH`:
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:../magma-2.2.0/lib
```

At this point you should be able to build and run `face-rec` for GPU.

#### OpenCV

If you want to use the `face-crop` tool, you will need OpenCV, which is a computer vision library which has interfaces in C++ and Python. The easiest way to install OpenCV is to install the Python package:
```
# with apt-get
sudo apt-get install python-opencv

# or with pip
pip install opencv-python
```

## Windows

If you have Windows 10, you can run an [Ubuntu environment](https://msdn.microsoft.com/en-us/commandline/wsl/about) and install the project in the same way as in a normal Ubuntu installation. This feature is still in beta so it is not guaranteed to work.

Otherwise, the best way to use the project in Windows is with [MSYS2](http://www.msys2.org/), which provides a minimal Unix-like environment. Follow the instructions on this page to install MSYS2 and set up the package manager. After that you can use `pacman` to install all of the necessary command-line tools (and a few useful ones to boot):

`pacman -S diffutils gcc gcc-fortran gdb git make man mingw-w64-x86_64-imagemagick python2 mingw64-w64-x86_64-python2-pip tar unzip`

You should probably make a shortcut to `mingw64.exe` in your MSYS2 installation for easiest use. From here you should be able to install OpenBLAS as described in the Ubuntu section. MAGMA and OpenCV have not yet been confirmed.

## OS X

(Experimental)

#### Homebrew

To install Homebrew:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
#### OpenBLAS
To install OpenBLAS (This will take approx. 1 - 1.5 hours):
```
brew install homebrew/science/openblas
```