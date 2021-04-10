# Installation (10-04-2021)
 
## on Windows 10. 

This guide will explain how to install pyCSAMT on a Windows 10 system using Anaconda GUI and Python 3.7. Install Anaconda Python 3.7 from https://www.anaconda.com/distribution/

[note](#Note)To use the full functionalities of pyCSAMT, it's better to set a new environment to avoid conflicts of packages. Indeed, pyCSAMT can run with basics python sub-packages without its inner modeling subpackage.  When the modeling package is called, pyCSAMT will automatically install 'MTpy'toolkit with its required dependencies like **geopandas**, **netcdf**, **pyyaml**, **gdal** and **libgdal**. Therefore, it's recommended to create a new environment. 
you have a choice to install `pycsamt` using either anaconda GUI or using a terminal (Anaconda Prompt) 
If you are comfortable using a terminal, the installation can be completed using an Anaconda Prompt.


### Installation using Anaconda Prompt

* Create a new environment using `conda create --name pycsamt`
* Activate the environment using `conda activate pycsamt`

Install required packages (Not compolsory):

* conda install `gdal libgdal geopandas netcdf4 pyyaml`
* `pip install obspy`
* `conda install mtpy`
* `pip install obspy`

The installation of the required sub-packages above can be skipped. After 'pycsamt' is installed , you can run the modeling subpackage, and all required packages will be installed automatically as a subprocess. 

After the steps carried out successfully  :
 
* Change directory to the location where you want the **pycsamt** code to be cloned to The Anaconda terminal is a Windows command prompt, so type `DRIVE_LETTER:` to change to the appropriate drive and **cd path\to\directory** to change directories.
* Run the command git clone https://www.github.com/WEgeophysics/pyCSAMT
* Once cloned, move into the cloned pyCSAMT directory with cd pyCSAMT

###  Installation using Anaconda GUI 

Creating a new environment with Anaconda GUI following steps below. 

* After installing Anaconda, open the Anaconda Navigator app
* In the left sidebar, select Environments, then at the bottom of the window select Create
* Give your new environment a suitable name and select Python 3.7 as the package, then press the green Create button to confirm:

![IstallationGUI](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/installation_img/anacondagui.png)

If you want to install `mtpy` manually as additional dependency, follow the following step below  or click on the link to [MTpy installation guide](#https://github.com/MTgeophysics/mtpy/wiki/MTPy-installation-guide-for-Windows-10-and-Ubuntu-18.04): 

Select the environment you have created from the list of available environments
In the packages window to the right, select _Not installed_ from the drop down and enter `mtpy` in the search field
Select  also the checkboxes next to  `gdal` and ` libgdal `, then click the Apply button in the lower right corner
A window will display confirming dependencies to install, click Apply
Repeat the process for the following additional packages: `geopandas`, `netcdf4` and `pyyaml`. 

![IstallationGUI2](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/installation_img/anacondagui2.png)

it's possible to run pycsamt in Anaconda Navigator  from within tthe new environment created and all will have access to pycsamt. The example below rshow the effectiveness to run pycsamt on Spyder through Anaconda Navigator . 

![IstallationGUI3](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/installation_img/spydergui.png)

## On linux (Ubuntu 18.04) 

Version 18.04  can be downloaded [here](#https://releases.ubuntu.com/18.04/) judged stable than Ubuntu 20.4. These instructions have been tested with Ubuntu version 18.04. If you are using a different distribution, the name of your package manager may be different as well as available package versions.

`pycsamt` can be installed on Linux with Anaconda  to handle OS dependencies for you. Actually, `pycsamt`  have not been tested yet on linux without Anaconda. If you use a GUI desktop environment with your Linux OS, then you can download Anaconda for your OS (https://www.anaconda.com/distribution/) and follow the Anaconda GUI instructions above.

If you  use the terminal by running Ubuntu server, follow these instructions:

Visit https://repo.anaconda.com/archive/ to find the latest or desired Linux install script (e.g. Anaconda3-2020.02-Linux-x86_64.sh)

* Download the script with `curl -O https://repo.anaconda.com/archive/Anaconda3-2020.02-Linux-x86_64.sh` (Adjusting script with your current version)
* Run the script with `./Anaconda3-2020.02-Linux-x86_64.sh `
* Create a new environment using `conda create --name pycsamt`
* Activate the environment using `conda activate pycsamt`
* Install required dependancies:
* conda `install mtpy gdal libgdal geopandas netcdf4 pyyaml`

The following instructions  is to install `pycsamt`

* Change directory to the location where you want the `pycsamt` code to be cloned
* Run the command git clone https://www.github.com/WEgeophysics/pyCSAMT
* Once cloned, move into the cloned `pyCSAMT` directory with cd pycsamt
* Run the command pip install .
* This command installs the `pycsamt` code as a package in your created Python environment. 

## Note about PyPi Installation

A [PyPi release](#https://pypi.org/project/pycsamt/) of pyCSAMT is not available yet. Work is on progress to deploy and to  to substitute installing from the repository with installing from PyPi using:

* `pip install pyscamt`

At the current time this is not recommended as the PyPi release is not available yet. It is recommended to install from the repository to get the latest development code. 
