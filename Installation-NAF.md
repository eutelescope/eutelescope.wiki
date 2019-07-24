# NAF Installation

See http://eutelescope.web.cern.ch/content/installation for general instuctions.


## BIRD (HTCondor) former NAF at DESY

<!---
Computercluster: https://confluence.desy.de/pages/viewpage.action?pageId=67639562
```
USER@naf-atlas16:~$ cat /etc/*-release
Scientific Linux release 6.9 (Carbon)
```
--->

Log in inside the DESY network, here e.g. for ATLAS
```
ssh USER@naf-atlas
```

Choose installation location (e.g. on dust) and define path using the ILCSOFT environment variable:
```
export ILCSOFT=/nfs/dust/atlas/user/USER/NAME
mkdir -p $ILCSOFT
```
USER is your DESY account name, as NAME you can set eutelescope for example.

Enable the right compilers, modern git version and environments:
```
scl enable devtoolset-4 rh-git29 bash
```

Get code and branch adjusted for NAF:
```
cd $ILCSOFT
git clone -b master https://github.com/eutelescope/ilcinstall 
```

Run the full/stand-alone installation (July 2019: successfully tested!):
```
cd ilcinstall
./ilcsoft-install -i releases/release-desynaf-standalone.cfg
```
or using pre-compiled resources (July 2019: not working on NAF):
```
./ilcsoft-install -i releases/release-desynaf-cvmfs.cfg
```

## Modification & Re-Compiling

If you are changing code in Eutelescope after a installation in `v01-19-02/Eutelescope/master/` and you want to re-compile the code, just run here the building:
```
cd v01-19-02/Eutelescope/master/build/
make install
```
