# Before we get started

The polarimetry mode of the Robert Stobie Spectrograph (RSS) on the South African Large Telescope (SALT) is able to observe spectro-polarimetry data that are either linearly or circularly polarized. The data can be reduced using the polSALT software. The beta version of the polSALT software, written by Kenneth Nordsieck, will be used throughout this tutorial. Please refer to [this page](https://github.com/saltastro/polsalt) for the download and installation instructions.

Enrico Kotze has also developed a graphical user interface (GUI) for the polSALT software to aid in the reduction process. The GUI can be downloaded [here](http://www.saao.ac.za/~ejk/polsalt/code/reducepoldataGUI-v1.3.tar.gz) and the installation instructions are also included in the tarball. The advantage in using the GUI is that it follows a stepwise approach to the reduction of spectro-polarimetric data as opposed to the 'all-in-one' approach of the current command line master script used in the polSALT beta version. This allows the user to evaluate and redo, if necessary, each reduction step before proceeding to the next step. Most importantly, the GUI visualises the extraction of a target spectrum with interactive settings to select appropriate extraction and background windows. 

Please note that I'll be using the polSALT GUI throughout the tutorial. 

## The data

The data supplied from SALT is supplied to users as a single tarball and contains a raw and product folder. The unprocessed and processed data are respectively stored in the raw and product folder.

The polSALT software **ALWAYS** uses the raw folder as the initial starting point for the reduction process.

# The reduction process

We start by launching the GUI (via the terminal): `python -W ignore home/polsalt-beta/reducepoldataGUI.py &`. You will be greeted with the following screen once the command has been executed:
[[Figures/GUI_1_wiki.png]]

When you run the command for the first time it may take a little while for the GUI to pop up. We also need to specify/confirm a few file locations before the data reduction process can be started.  

<ul style="list-style-type:disc;">
  <li>POLSALT code directory: this is the folder where you have installed the polSALT software.</li>
  <li>Top level data directory: this is the folder where your data is located.</li>
  <li>Raw data directory: this is the folder that contains the raw SALT data. </li>
  <li>Science data directory: this folder is automatically created when polSALT is run and contains the output from the software.</li>
</ul>  

From the drop down menu in the figure, one can see the six different reduction steps of the polSALT software. We will go through these steps one-by-one.






<!--

<figure>
<img src="Figures/GUI_1_censored.jpg" alt="Gui 1" />
<figcaption>
 Small picture of a kitten, graciously shared by <a href="http://placekitten.com">placekitten.com</a>
 </figcaption>
</figure>
-->

# The workflow: 

