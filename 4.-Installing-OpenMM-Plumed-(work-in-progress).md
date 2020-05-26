See https://github.com/openmm/openmm-plumed

```
module add cmake
module add gnu
module add cuda
module add openmm
module add plumed

git clone https://github.com/openmm/openmm-plumed
cd openmm-plumed
mkdir build
cd build
cmake .. -DOPENMM_DIR=$OPENMM_HOME   -DCMAKE_INSTALL_PREFIX=$OPENMM_HOME -DPLUMED_INCLUDE_DIR=$HOME/Apps/plumed-2.6.0/include/plumed -DPLUMED_LIBRARY_DIR=$HOME/Apps/plumed-2.6.0/lib 
make
make install
make PythonInstall
```