# Installation

see http://eutelescope.web.cern.ch/content/installation

## Quick installations

### BIRD (HTCondor) former NAF at DESY

Computercluster: https://confluence.desy.de/pages/viewpage.action?pageId=67639562
```
USER@naf-atlas16:~$ cat /etc/*-release
Scientific Linux release 6.9 (Carbon)
```

Log in inside the DESY network, here e.g. for ATLAS
```
ssh USER@naf-atlas
```

Define path, e.g. in dust
```
export ILCSOFT=/nfs/dust/atlas/user/USER/NAME
```

Get code and branch adjusted for NAF:
```
cd $ILCSOFT
git clone https://github.com/eutelescope/ilcinstall
cd ilcinstall
git checkout -b dev-desynaf origin/dev-desynaf
```

Enable the right compilers and environments:
```
scl enable devtoolset-4 bash
```

Run the installation:
```
./ilcsoft-install -i examples/eutelescope/release-standalone.cfg
```
