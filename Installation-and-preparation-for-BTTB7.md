# Instructions for the installation and preparation for the BTTB7 hands-on for EUTelescope

**Please bring your Laptop to the tutorials -- even if you don't have an installation.**

There are different options to use/install EUTelescope in advance

* Come with your installation on your **Laptop**: Run the installation according to http://eutelescope.web.cern.ch/content/installation

* Have an installation on the **NAF (DESY)** according to https://github.com/eutelescope/eutelescope/wiki/Installation

* Run our **docker** image wherever you want: Run the docker image according to this [instructions](https://github.com/eutelescope/eutelescope.github.io/blob/master/files/instructions_docker_eutelescope.pdf)

* To install the EUTelescope on **lxplus** follow these steps:

  1. `export ILCSOFT=/path/where/you/want/to/install`
  2. `mkdir -p $ILCSOFT && cd $ILCSOFT`
  3. `git clone -b dev-findpython https://github.com/eutelescope/ilcinstall $ILCSOFT/ilcinstall`
  4. `scl enable rh-git29 bash`
  5. `source /cvmfs/sft.cern.ch/lcg/releases/LCG_88/ROOT/6.08.06/x86_64-slc6-gcc62-opt/ROOT-env.sh`
  6. `cd ilcinstaller` and open the file `examples/eutelescope/release-standalone.cfg` and replace the lines 157 and 158 with:
`ROOT_PATH= "/cvmfs/sft.cern.ch/lcg/releases/LCG_88/ROOT/6.08.06/x86_64-slc6-gcc62-opt/"`
`ilcsoft.use( ROOT( ROOT_PATH ))`
  7. `./ilcsoft-install -i examples/eutelescope/release-standalone.cfg`
  8. Wait more than one hour


To get the version needed for this tutorial, please switch the branch and re-compile (step 1-3 only if you haven't set it yet):
1. `cd $ILCSOFT/v01-19-02/Eutelescope/master/`
2. `source ../../init_ilcsoft.sh`
3. `source build_env.sh`
4. `git fetch origin`
5. `git checkout -b BTTB7 origin/BTTB7gbl_work`
6. `cd build`
7. `rm -rf * && cmake ..`
8. `make install`

***

***
* A working installation is provided on lxplus for users with access to afs and cvmfs. To use it follow the next points:

1. `scp -r /afs/cern.ch/work/e/edrossi/public/BTTBExample/v01-19-02/Eutelescope/master/jobsub/examples /path/you/want`
2. Access the example you want to run on and open its configuration file. Modify the BasePath to your full path to the example folder.
3. `source /afs/cern.ch/work/e/edrossi/public/BTTBExample/v01-19-02/Eutelescope/master/build_env.sh`
4. `source /afs/cern.ch/work/e/edrossi/public/BTTBExample/v01-19-02/init_ilcsoft.sh`

<!---
[instruction](/files/instructions_docker_eutelescope.pdf "Instructions").
[[files/instructions_docker_eutelescope.pdf]]
--->

***

Run one of these examples in jobsub/examples/... and follow the README.md there:
* GBL_noDUT
* GBL_SUT
* GBL_DUT

***
If you don't have afs access, please get the data files here
* https://desycloud.desy.de/index.php/s/tSqPCcFFMJWaaFJ

### GBL_noDUT

For getting the GBL_noDUT run701 raw file (EUDAQ2 data, already converted):
* Go to: EutelTestData/TestExampleGBL_noDUT
* Download just this file: `run000701.slcio`

For the GBL_noDUT run117 raw file (EUDAQ1 raw data, will be converted in the first step):
* Go to: EutelTestData/TestExampleGBL_noDUT
* Download just this file: `run000117.raw`

### GBL_SUT

For getting the GBL_SUT run699 raw file (EUDAQ2 data, Alu sample):
* Go to: EutelTestData/TestExampleGBL_SUT
* Download just this file: `run000699.slcio`

For getting the GBL_SUT run681 raw file (EUDAQ2 data, Cu sample):
* Go to: EutelTestData/TestExampleGBL_SUT
* Download just this file: `run000699.slcio`

For the GBL_noDUT run117 raw file (EUDAQ1 raw data, Cu sample):
* Go to: EutelTestData/TestExampleGBL_SUT
* Download just this file: `run000110.raw`

### GBL_DUT

For getting the GBL_DUT run2365 raw file (EUDAQ2 data):
* Go to: EutelTestData/TestExampleGBL_DUT
* Download just this file: `run002365.slcio`