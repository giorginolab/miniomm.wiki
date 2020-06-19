```
from htmd.protocols.production_v6 import Production

md = Production()
md.runtime = 1000
md.timeunits = 'ns'
md.temperature  = 300
md.acemd.bincoordinates = 'output.coor'
md.acemd.extendedsystem  = 'output.xsc'
md.write('edir_amber_343K','pdir_amber_343K')
```