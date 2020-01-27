# Instructions for the installation and preparation for the BTTB8 hands-on for EUTelescope

**Please bring your Laptop to the tutorials -- even if you don't have an installation.**

There are different options to use/install EUTelescope in advance:


...

## Example files (in case of no AFS access)

If you do not have an access to AFS, you can download the data files for the examples manually from https://desycloud.desy.de/index.php/s/RxrpCyQrMJycct5.
For today's tutorial, we will need only the following files:
* noDUT: https://desycloud.desy.de/index.php/s/RxrpCyQrMJycct5/download?path=%2FTestExampleGBL_noDUT&files=run000701.slcio
* SUT: https://desycloud.desy.de/index.php/s/RxrpCyQrMJycct5/download?path=%2FTestExampleGBL_SUT&files=run000681.slcio
* DUT: https://desycloud.desy.de/index.php/s/RxrpCyQrMJycct5/download?path=%2FTestExampleGBL_DUT&files=run002365.slcio

To access the downloaded files, please specify the location to the data files in the configuration file for the appropiate example you want tom execute in the `NativePath`.
E.g. for the noDUT example, the configuration file `config_DESY2018.cfg` should look in the beginning like this:
`# =============================================================================
#
# examples/GBL_noDUT
#
# =============================================================================
#
# Check the README for information
#
# =============================================================================

[DEFAULT]

# path to this config file
BasePath	        = %(eutelescopepath)s/jobsub/examples/GBL_noDUT

# set the folder which contains the raw/native data files
NativePath              = /ABSOLUTEPATH_TO_WHERE_THE_DATA_FILES_WERE_DOWNLOADED/

# the location of the steering templates
TemplatePath		= %(BasePath)s/steering-templates
`
