# Instructions for the installation and preparation for the BTTB7 hands-on for EUTelescope

**Please bring your Laptop to the tutorials -- even if you don't have an installation.**

There are different options to use/install EUTelescope in advance

* Come with your installation on your Laptop: Run the installation according to http://eutelescope.web.cern.ch/content/installation

* Have an installation on the NAF (DESY) according to https://github.com/eutelescope/eutelescope/wiki/Installation

* Run our docker image wherever you want: Run the docker image according to this [instructions](https://github.com/eutelescope/eutelescope.github.io/blob/master/files/instructions_docker_eutelescope.pdf)

* A working installation is provided on lxplus for users with access to afs and cvmfs. To use it follow the next points:

1. `scp -r /afs/cern.ch/work/e/edrossi/public/BTTBExample/v01-19-02/Eutelescope/master/jobsub/examples /path/you/want`
2. Access the example you want to run on and open its configuration file. Modify the BasePath to your full path to the example folder.
3. `source /afs/cern.ch/work/e/edrossi/public/BTTBExample/v01-19-02/Eutelescope/master/build_env.sh`
4. `source /afs/cern.ch/work/e/edrossi/public/BTTBExample/v01-19-02/init_ilcsoft.sh`

then enter the folder GBL_DUT and open the file config.cfg. In that file change the BasePath to the full path of your current GBL_DUT folder. Then copy and paste this:

source /afs/cern.ch/work/e/edrossi/public/BTTBExample/v01-19-02/Eutelescope/master/build_env.sh
source /afs/cern.ch/work/e/edrossi/public/BTTBExample/v01-19-02/init_ilcsoft.sh

<!---
[instruction](/files/instructions_docker_eutelescope.pdf "Instructions").
[[files/instructions_docker_eutelescope.pdf]]
--->

* Have an installation on LXPLUS (CERN): You are lucky, we are not that experienced with this environment. So please show us how you have managed it :)
