# Before we get started

The polarimetry mode of the Robert Stobie Spectrograph (RSS) on the South African Large Telescope (SALT) is able to observe spectro-polarimetry data that are either linearly or circularly polarized. The data can be reduced using the polSALT software. The beta version of the polSALT software, written by Kenneth Nordsieck, will be used throughout this tutorial. Please refer to [this page](https://github.com/saltastro/polsalt) for the download and installation instructions.

Enrico Kotze has also developed a graphical user interface (GUI) for the polSALT software to aid in the reduction process. The GUI can be downloaded [here](http://www.saao.ac.za/~ejk/polsalt/code/reducepoldataGUI-v1.3.tar.gz) and the installation instructions are also included in the tarball. The advantage in using the GUI is that it follows a stepwise approach to the reduction of spectro-polarimetric data as opposed to the 'all-in-one' approach of the current command line master script used in the polSALT beta version. This allows the user to evaluate and redo, if necessary, each reduction step before proceeding to the next step. Most importantly, the GUI visualises the extraction of a target spectrum with interactive settings to select appropriate extraction and background windows. 

<TABLE>
   <TR>
      <TD>Data 1</TD>
      <TD>Data 2</TD>
   </TR>
   <TR>
      <TD>Data 3</TD>
      <TD>Data 4</TD>
   </TR>
   <TR>
      <TD>Data 5</TD>
      <TD>Data 6</TD>
   </TR>
</TABLE>

# The reduction process

Please note that I'll be using the polSALT GUI throughout the tutorial. 

Launching the GUI (via terminal): `python -W ignore reducepoldataGUI.py &`



