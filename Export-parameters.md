Here are the available parameters for the export step:

#### Required
* `-i <path to the 1st channel config> -i <path to the 2nd channel config> ...`

#### Optional
* `-f <output cube size>` - sets the size of the output N5 cell (default is 128). The z-size is adjusted automatically with respect to the pixel resolution
* `--min <xMin,yMin,zMin>` - min coordinate of the export
* `--max <xMax,yMax,zMax>` - max coordinate of the export
* `--blending` - export using the old blending strategy (default is the new max-border-distance hardcut strategy)