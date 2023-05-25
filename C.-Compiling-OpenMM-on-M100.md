You will need to adapt these instructions to the current OpenMM version (8.0.0 as of this writing).


## Download

```
version=8.0.0
wget -O- https://github.com/openmm/openmm/archive/$version.tar.gz | tar -zxvf-
```

## Create a conda environment with prerequisites

```
conda create -n openmm8-test  
conda activate openmm8-test
conda install -c conda-forge cmake make cython swig fftw doxygen numpy
```


## Build

If you need to start over a build, e.g. to install in a different environment, delete the `build` directory.

```
cd openmm-$version
mkdir build
cd build


module add cuda
cmake .. -DSWIG_EXECUTABLE=`which swig` -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX
make -j16
make install
make PythonInstall

```

## Test installation

```
export OPENMM_CUDA_COMPILER=nvcc   # This may or may not be needed
python -m openmm.testInstallation
```

```
OpenMM Version: 7.5
Git Revision: Unknown

There are 3 Platforms available:

1 Reference - Successfully computed forces
2 CPU - Successfully computed forces
3 CUDA - Successfully computed forces

Median difference in forces between platforms:

Reference vs. CPU: 6.30342e-06
Reference vs. CUDA: 6.7277e-06
CPU vs. CUDA: 6.53386e-07

All differences are within tolerance.
```

## Test speed

```
cd $CONDA_PREFIX/examples
python benchmark.py  --test pme --device 1 --platform CUDA --seconds 5
```
 
