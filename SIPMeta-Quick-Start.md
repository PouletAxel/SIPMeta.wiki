## Introduction 

SIPMeta is a tool to create both normal and bullseye transformed average metaplots of Hi-C, HiChIP, or ChIA-PET data. This program is written in java with a helper python script and can be run on Linux, Windows, or MAC systems and includes either command line options or a graphical user interface.

## Installation
 
1. Download the latest SIPMeta jar file (https://github.com/PouletAxel/SIPMeta/releases) with java 8
available on the server or computer. Because this is a jar file, MAC users may have to change the default
security settings to enable the download.
2. Download the dependencies which will be used within SIPMeta later:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*  The bullseye.py script also located at https://github.com/PouletAxel/SIPMeta/releases

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; a. bullseye.py requires python 3. Additionally, the following python packages are required:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. matplotlib (`pip install matplotlib`)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ii. numpy (`pip install numpy`)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; iii. scipy (`pip install scipy`)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*  A loops file which can be generated with SIP: https://github.com/PouletAxel/SIP/releases

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* 2-D data to summarize over the loops. Either:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; a. The output folder of SIP

2. Download the dependencies which will be used within SIP later:
    * **a. juicer toolbox:** A program used to dump the data from the .hic file is available here:(https://github.com/aidenlab/juicer/wiki/Download), (Durand et al., 2016).

    * **b. cooler and cooltols:** if you want use SIP with .mcool file you have to install cooler (https://github.com/mirnylab/cooler)  (version >= 0.8.6) and cooltools (https://github.com/mirnylab/cooltools) (version >= 0.3.0). **But those dependencies are not necessary if you are only running SIP with .hic file.** 

    * c. **Chromosome size file:** with each chromosome. The format is each line tab-delimited with:

> `chrName   size`
## Command line usage

`simple <loopsFile> <RawData> <script> <sMetaPlot> <sImg> [options]`

`subtraction <loopsFile> <RawData1> <RawData2> <script> <sMetaPlot> <sImg> [options]`

`hic simple <loopsFile> <hicFile1> <outdir> <chrSizeFile> <JuicerBoxTools.jar> <script> <sMetaPlot> <sImg> [options]`

`hic subtraction <loopsFile> <hicFile1> <hicFile2> <outdir1> <outdir2> <chrSizeFile> <JuicerBoxTools.jar> <script> <sMetaPlot> <sImg> [options]`

More information for the command line mode [here](https://github.com/PouletAxel/SIPMeta/wiki/Command-line-usage)

## GUI usage for SIP output

GUI usage info [here](https://github.com/PouletAxel/SIPMeta/wiki/GUI-usage-for-input-from-SIP-format)

## GUI usage for .hic file

GUI usage info [here](https://github.com/PouletAxel/SIPMeta/wiki/GUI-usage-for-input-from-.hic-format)
