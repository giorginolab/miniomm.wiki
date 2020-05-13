# Install Miniconda

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-ppc64le.sh
bash ./Miniconda3-latest-Linux-ppc64le.sh -bfp $HOME/anaconda
$HOME/anaconda/bin/conda init bash
```

Logout and login again.

# OpenMM

## Install prerequisites

```
conda install swig numpy cython
```

## Download and build

```
wget https://github.com/openmm/openmm/archive/7.4.1.tar.gz
tar -zxvf 7.4.1.tar.gz

module add cmake
module add cuda/10.1
module add gnu/8.4.0

cd openmm-7.4.1
mkdir build
cd build

cmake .. -DSWIG_EXECUTABLE=`which swig` -DCMAKE_INSTALL_PREFIX=$HOME/openmm
make -j16
make install
make PythonInstall

```

## Test installation

```
export OPENMM_CUDA_COMPILER=nvcc
python -m simtk.testInstallation
```

As of OpenMM 7.4.1, the CPU platform seems buggy. This seems reported [here](https://github.com/openmm/openmm/issues/2470). We only care about CUDA.

```
OpenMM Version: 7.4.1
Git Revision: 068f120206160d5151c9af0baf810384bba8d052

There are 3 Platforms available:

1 Reference - Successfully computed forces
2 CPU - Successfully computed forces
3 CUDA - Successfully computed forces

Median difference in forces between platforms:

Reference vs. CPU: 0.194358  *** LARGE DIFFERENCE **
Reference vs. CUDA: 6.73291e-06
CPU vs. CUDA: 0.199485  *** LARGE DIFFERENCE **
```

## Test speed

```
cd $HOME/openmm/examples
python benchmark.py --heavy --precision=mixed --test pme --device 1 --platform CUDA --seconds 20
```

# Create a Modulefile

```
mkdir -p $HOME/.modulefiles/openmm
mcedit ~/.modulefiles/openmm/7.4.1
```

And copy the following in

```
#%Module
set p $env(HOME)/openmm
setenv OPENMM_HOME $p
setenv OPENMM_CUDA_COMPILER nvcc
prepend-path LD_LIBRARY_PATH $p/lib
```
