# Instructions for the installation and preparation for the BTTB8 hands-on for EUTelescope

**Please bring your Laptop to the tutorials -- even if you don't have an installation.**

***

## Installation
There are different options to use/install EUTelescope in advance:

--- for now, please refer to the information in [BTTB7-instructions](https://github.com/eutelescope/eutelescope/wiki/Installation-and-preparation-for-BTTB7), this will be updated later this day ---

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

### **Docker**:
- more to follow here...

### **AFS**
- ...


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
