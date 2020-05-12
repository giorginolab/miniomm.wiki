See https://github.com/openmm/openmm-plumed

```
module add cmake
module add gnu
module add cuda

git clone https://github.com/openmm/openmm-plumed
cd openmm-plumed
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/Apps/openmm-plumed -DOPENMM_DIR=$HOME/Apps/openmm \
  -DPLUMED_INCLUDE_DIR=$HOME/Apps/plumed-2.6.0/include/plumed -DPLUMED_LIBRARY_DIR=$HOME/Apps/plumed-2.6.0/lib \
  -DCMAKE_INSTALL_PREFIX=$HOME/Apps/openmm-plumed
make
make install
make PythonInstall
```