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

## Test speed

```
cd $HOME/openmm/examples
python benchmark.py --heavy --precision=mixed --test pme --device 1 --platform CUDA --seconds 20
```

