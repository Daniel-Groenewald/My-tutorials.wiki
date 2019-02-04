# Before we get started

The beta version of the polSALT software, written by Kenneth Nordsieck, will be used throughout this tutorial. Please refer to [this page](https://github.com/saltastro/polsalt) for the download and installation instructions.

Enrico Kotze has also developed a graphical user interface (GUI) for the polSALT software to aid in the reduction process. The GUI can be downloaded [here](http://www.saao.ac.za/~ejk/polsalt/code/reducepoldataGUI-v1.3.tar.gz) and the installation instructions are also included in the tarball. The GUI follows a stepwise approach to the reduction of spectro-polarimetric data as opposed to the 'all-in-one' approach of the current command line master script used in the polSALT beta version. This allows the user to evaluate and redo, if necessary, each reduction step before proceeding to the next step. Most importantly, the GUI visualises the extraction of a target spectrum with interactive settings to select appropriate extraction and background windows. 

I will be using the GUI throughout this tutorial 

# E

 he polarimetry mode of the Robert Stobie Spectrograph (RSS) is able to observe spectro-polarimetry data that are either linearly or circularly polarized. The data can be reduced using the polSALT software. We demonstrate a set of new helpful tools, more specifically showcasing a new graphical user interface (GUI) for the beta version of the polSALT software. The GUI follows a stepwise approach to the reduction of spectro-polarimetric data as opposed to the 'all-in-one' approach of the current command line master script used in the polSALT beta version. This allows the user to evaluate and redo, if necessary, each reduction step before proceeding to the next step. Most importantly, the GUI visualises the extraction of a target spectrum with interactive settings to select appropriate extraction and background windows. The current polSALT software is only capable of reducing data that are linearly polarized however. We briefly touch on data tools that are currently under development, i.e. the addition of data tools capable of reducing circular polarized RSS data.

