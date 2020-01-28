# Instructions for the installation and preparation for the BTTB8 hands-on for EUTelescope

**Please bring your Laptop to the tutorial -- even if you don't have an installation.**

***

## Installation
There are different options to install EUTelescope in advance:

### **Local** installation on your Laptop:
- run the installation following the README of [ilCinstall](https://github.com/eutelescope/iLCInstall) for local
- for the `standalone` version, a complete ROOT version is installed (takes some time...)
- for the `nocmakenoroot` version, you need a CMake and ROOT installation (for ROOT, the GDML build option have to be enabled!)

### **DESYNAF** installation:
- run the installation following the README of [ilCinstall](https://github.com/eutelescope/iLCInstall) for DESYNAF
- for the `standalone` version, a complete ROOT version is installed (takes some time...)
- for the `cvmfs` version, a ROOT environment is sourced from CVMFS as appropriate to the system

### **LXPLUS** installation:
- run the installation following the README of [ilCinstall](https://github.com/eutelescope/iLCInstall) for LXPLUS
- the `cvmfs` version uses a ROOT environment from CVMFS
- a `standalone` version is currently not available due to ROOT issues

***

## Usage (without installation)

There are also different options to just use EUTelescope for the tutorial:

### **Docker**:
- We provide a number of Docker images set up on different operating systems, for the tutorial, you can use [this](https://hub.docker.com/repository/docker/eutelescope/eutel-ubuntu18).

#### **Locally**
- To start an interactive session with bindings to the outside world by a input and output folder, you can just use this command:
```
docker run -it --mount type=bind,source=ABSOLUTE_OUTPUTPATH,target=/output eutelescope/eutel-ubuntu18:latest
```
- You start directly in the EUTelescope folder with an already set-up environment, moreover the needed data files for the examples are available.
- To analyse the output, please copy the output files to the `/output` folder as outside mounting point.

#### **Singularity**
- To start an interactive session you can just use this command:
```
docker run -it --mount type=bind,source=ABSOLUTE_OUTPUTPATH,target=/output eutelescope/eutel-ubuntu18:latest
```
- LXPLUS has some peculiarities with Singularity, e.g. AFS is already bound in and therefore can be used.
- First, go to the EUTelescope installation with `cd $EUTELESCOPE` and source again with `source build_env.sh`.
- Then, go to your AFS space and create an analysis folder there. Copy the files from the example and execute the reconstruction there. It is then already transported to the outside world.

### **AFS**
- You can source a provided EUTelescope installation from AFS (not preferred option, maybe slow).

#### **AFS from NAF**
- First, create a folder at your location and copy the examples files for analysis:
```
cp -r /afs/desy.de/user/a/arling/public/ilcsoft/eutel_v02-00-00/Eutelescope/master/jobsub/examples/EXAMPLE /PATH/YOU/WANT/
```
- You have to change now the `BasePath` in the corresponding configuration file to specify your path where you will run the analysis.
- Finally, you can source the build environment of EUTelescope by:
```
source /afs/desy.de/user/a/arling/public/ilcsoft/eutel_v02-00-00/Eutelescope/master/build_env.sh
```
- Now, you are ready for performing your analysis.

#### **AFS from LXPLUS**
- First, create a folder at your location and copy the examples files for analysis:
```
cp -r /afs/cern.ch/user/j/jaarling/public/BTTB8/eutel_v02-00-00/Eutelescope/master/jobsub/examples/EXAMPLE /PATH/YOU/WANT/
```
- You have to change now the `BasePath` in the corresponding configuration file to specify your path where you will run the analysis.
- Finally, you can source the build environment of EUTelescope by:
```
source /afs/desy.de/user/a/arling/public/ilcsoft/eutel_v02-00-00/Eutelescope/master/build_env.sh
source /afs/desy.de/user/a/arling/public/ilcsoft/eutel_v02-00-00/init_ilcsoft.sh
```
- Now, you are ready for performing your analysis.

***

## Example files (in case of no AFS access)

If you do not have an access to AFS, you can download the data files for the examples manually from https://desycloud.desy.de/index.php/s/RxrpCyQrMJycct5.
For today's tutorial, we will need only the following files:
* noDUT: https://desycloud.desy.de/index.php/s/RxrpCyQrMJycct5/download?path=%2FTestExampleGBL_noDUT&files=run000701.slcio
* SUT: https://desycloud.desy.de/index.php/s/RxrpCyQrMJycct5/download?path=%2FTestExampleGBL_SUT&files=run000681.slcio
* DUT: https://desycloud.desy.de/index.php/s/RxrpCyQrMJycct5/download?path=%2FTestExampleGBL_DUT&files=run002365.slcio

To access the downloaded files, please specify the location to the data files in the configuration file for the appropiate example you want to execute in the `NativePath`.
E.g. for the noDUT example, the configuration file `config_DESY2018.cfg` should look in the beginning like this:
```
...
[DEFAULT]
BasePath	        = %(eutelescopepath)s/jobsub/examples/GBL_noDUT
NativePath              = /ABSOLUTEPATH_TO_WHERE_THE_DATA_FILES_WERE_DOWNLOADED/
TemplatePath		= %(BasePath)s/steering-templates
...
```
