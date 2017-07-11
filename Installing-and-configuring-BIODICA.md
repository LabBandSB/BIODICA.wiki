To install BIODICA, follow the instructions from README file.

The most sensitive step of BIODICA configuration is specifying the way to execute the MATLAB fastICA code which performs multiple runs of ICA computation, and perform the component stability analysis.

There are 3 ways of running the MATLAB code from BIODICA:

1. Using MATLAB installation

If a computer has an installed MATLAB, then one can specify the following option in the *config* file (path to MATLAB bin folder), e.g.

    MATLABFolder = C:/Matlab/bin

2. Using MATLAB RunTime

3. Using Docker

