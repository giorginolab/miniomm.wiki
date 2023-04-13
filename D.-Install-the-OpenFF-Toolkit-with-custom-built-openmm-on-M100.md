Current as of 13/8/2023.

# Install openff-toolkit

First, install openff-toolkit in a new conda environment. The *tonigi* channel contains `mdtraj` for ppc64le.

    conda create -n openff-test -c conda-forge -c tonigi openff-toolkit
    conda activate openff-test

# Build OpenMM

Next, add the packages required to build openmm

    conda install -c conda-forge cmake make cython swig fftw doxygen numpy

Finally, follow the instructions for building and installing openmm. 
The installation should overwrite the conda-supplied OpenMM.
Test it.
