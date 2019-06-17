For the help menu: java -jar SIPMeta.jar -h
metaplot Version 0.0.1 run with java 8
Usage:
simple <loopsFile> <RawData> <script> <sMetaPlot> <sImg> [-min MIN] [-max MAX] [-resMax
TRUE/FALSE][-z] [-s] [-t T] [-prefix PREFIX] [-c COLORSCHEME]
subtraction <loopsFile> <RawData1> <RawData2> <script> <sMetaPlot> <sImg> [-min MIN] [-max MAX]
[-resMax TRUE/FALSE][-z] [-s] [-t T] [-prefix PREFIX] [-c COLORSCHEME]
hic simple <loopsFile> <hicFile1> <outdir> <chrSizeFile> <JuicerBoxTools.jar> <script> <sMetaPlot>
<sImg> [-min MIN] [-max MAX] [-resMax TRUE/FALSE][-z] [-s][-t T] [-prefix PREFIX] [-c COLORSCHEME]
hic subtraction <loopsFile> <hicFile1> <hicFile2> <outdir1> <outdir2> <chrSizeFile> <JuicerBoxTools.jar>
<script> <sMetaPlot> <sImg> [-min MIN] [-max MAX] [-t T] [-prefix PREFIX] [-resMax TRUE/FALSE][-z]s] [-c COLORSCHEME]
sMetaPlot: size of the metaplot (default 21 bins). Must be an odd number
sImg: size of the image analysed by SIP (default 2000 bins)
chrSizeFile: path to the chr size file, with the same name of the chr as in the hic file
-norm: <NONE/VC/VC_SQRT/KR> only used with the hic option in juicer tools (default KR)
-resMax TRUE or FALSE: default true, if false take the smaller resolution
-c COLORSCHEME matplotlib_colors (Blues, BuGn, Greens, Purples, Reds, coolwarm, magma, inferno,
spectral, viridis) default Reds
-z znorm each ring
-t Threshold value tests the distance normalized value, all the value > T will be replaced by zero
-prefix Prefix name to append to output files
-s Trim edges to make a square plot with Manhattan distances
-min MIN minvalue for color scale
-max Max maxvalue for color scale
-cpu: Number of CPU used for processing (default 1)
-h, --help print help
[-
