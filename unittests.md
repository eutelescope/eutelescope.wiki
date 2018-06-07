```
cd $EUTELESCOPE/unittest
git clone https://github.com/google/googletest.git
cd $EUTELESCOPE/build
cmake -Dutest=ON ..
make install
```