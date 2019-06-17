## Command line

_For the help menu: java -jar SIPMeta.jar -h_

SIPMeta Version 1 run with java 8


More information for the command line mode [here](https://github.com/PouletAxel/SIPMeta/wiki/Explanations-of-Parameters)

#### Usage:

`simple <loopsFile> <RawData> <script> <sMetaPlot> <sImg> [options]`

`subtraction <loopsFile> <RawData1> <RawData2> <script> <sMetaPlot> <sImg> [options]`

`hic simple <loopsFile> <hicFile1> <outdir> <chrSizeFile> <JuicerBoxTools.jar> <script> <sMetaPlot> <sImg> [options]`

`hic subtraction <loopsFile> <hicFile1> <hicFile2> <outdir1> <outdir2> <chrSizeFile> <JuicerBoxTools.jar> <script> <sMetaPlot> <sImg> [options]`

#### Parameters:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **sMetaPlot**: size of the metaplot (default 21 bins). Must be an odd number

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **sImg**: size of the image analysed by SIP (default 2000 bins)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **chrSizeFile**: path to the chromosome size file, with the same name of the
chromosome as in the hic file

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-norm**: <NONE/VC/VC_SQRT/KR> only used with the hic option in juicer tools (default KR)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-resMax**: TRUE or FALSE: default true, if false take the smaller resolution

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-c**: COLORSCHEME matplotlib colors (Blues, BuGn, Greens, Purples, Reds, coolwarm, magma, inferno,spectral, viridis) default Reds

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-z**: znorm each ring

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-t**: Threshold value tests the distance normalized value, all the value > T will be replaced by zero

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-prefix**: Prefix name to append to output files

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-s**: Trim edges to make a square plot with Manhattan distances

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-min**: min value for color scale

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-max**: max value for color scale

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-cpu**: Number of CPU used for processing (default 1)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-h, --help**: print help
