Here are the available parameters for the flatfield step:

#### Required
* `-i <path to tile configuration file>`

#### Optional
* `-b <number of histogram bins>` (default is 256)
* `-p <background intensity value>` (default is 101 for the acquisitions that we have been working with)
* `--min <min histogram value>` (default is 80 for the acquisitions that we have been working with)
* `--max <max histogram value>` (default is 500 for the acquisitions that we have been working with)
* `--crop <xMin,yMin,zMin,xMax,yMax,zMax>` (default is `null` so the entire volume is used)