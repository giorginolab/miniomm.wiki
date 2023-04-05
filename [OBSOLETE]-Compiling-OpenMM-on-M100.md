You will need to adapt these instructions to the current OpenMM version (7.4.1 as of this writing).


## Create a conda environment

```
conda create -n openmm8-test  -c conda-forge cmake make cython swig fftw doxygen numpy
conda activate openmm8-test
```

## Install prerequisites

```
conda install swig numpy cython
```

## Download and build

```
wget https://github.com/openmm/openmm/archive/7.5.0.tar.gz
tar -zxvf 7.5.0.tar.gz

module add cmake
module add cuda/10.2
module add gnu/8.4.0

cd openmm-7.5.0
mkdir build
cd build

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
cd $HOME/Apps/openmm-7.5.0/examples
python benchmark.py --heavy --precision=mixed --test pme --device 1 --platform CUDA --seconds 20
```

# Create a Modulefile

```
mkdir -p $HOME/.modulefiles/openmm
mcedit ~/.modulefiles/openmm/7.5.0
```

And copy the following in

```
#%Module
set p $env(HOME)/Apps/openmm-7.5.0
setenv OPENMM_HOME $p
# setenv OPENMM_CUDA_COMPILER nvcc   # No longer ok as of sep-2020
prepend-path LD_LIBRARY_PATH $p/lib
```
