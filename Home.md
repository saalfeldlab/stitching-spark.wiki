Pipeline steps and input parameters are explained in the [README](https://github.com/saalfeldlab/stitching-spark/blob/master/README.md).

Full list of parameters (including optional and experimental ones):
* [Flatfield correction parameters](https://github.com/saalfeldlab/stitching-spark/wiki/Flatfield-parameters)
* [Stitching parameters](https://github.com/saalfeldlab/stitching-spark/wiki/Stitching-parameters)
* [N5 export parameters](https://github.com/saalfeldlab/stitching-spark/wiki/Export-parameters)
* [N5 export to slice TIFF conversion parameters](https://github.com/saalfeldlab/stitching-spark/wiki/Conversion-to-slice-TIFF-parameters)

The pipeline can be run locally or on an HPC cluster that has Apache Spark installed. Please see how to use the startup scripts for local machine runs and Janelia cluster in the main [README](https://github.com/saalfeldlab/stitching-spark/blob/master/README.md).

For running on popular cloud platforms, please see these pages:
* [Amazon Web Services](https://github.com/saalfeldlab/stitching-spark/wiki/Running-on-Amazon-Web-Services)
* [Google Cloud](https://github.com/saalfeldlab/stitching-spark/wiki/Running-on-Google-Cloud)

-----

The main branch uses translation-only registration of tiles. Support for affine models is experimental and is available in this branch: https://github.com/saalfeldlab/stitching-spark/tree/affine-stitching-with-uncertainty

The experimental affine-based registration algorithm is described in this wiki page: [Affine stitching algorithm](https://github.com/saalfeldlab/stitching-spark/wiki/Affine-stitching-algorithm)