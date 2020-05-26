[PLUMED](https://www.plumed.org//) is an engine for free energy calculations.

```
pver=2.6.0

wget https://github.com/plumed/plumed2/releases/download/v2.6.0/plumed-$pver.tgz
tar -zxvf plumed-$pver.tgz
cd plumed-$pver
./configure --prefix=$HOME/Apps/plumed-$pver
make -j8
make install

mkdir -p $HOME/.modulefiles/plumed
cp $HOME/Apps/plumed-$pver/lib/plumed/modulefile $HOME/.modulefiles/plumed/$pver
```

