# Prepare this first

```
mkdir $HOME/.modulefiles
```

Then add the following in the `.bashrc` file (`mcedit $HOME/.bashrc`):

```
export MODULEPATH=$MODULEPATH:$HOME/.modulefiles
module load gnu cuda openmm
```


