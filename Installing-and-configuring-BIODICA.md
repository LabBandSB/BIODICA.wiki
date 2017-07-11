To install and launch BIODICA GUI or in command line, follow the instructions from <a href="https://github.com/LabBandSB/BIODICA/blob/master/README.md">README</a> file.

Here we provide details on the most sensitive step of BIODICA configuration, specifying the way to execute the MATLAB fastICA code (which performs multiple runs of ICA computation, and perform the component stability analysis).

There are 3 ways of running the MATLAB code from BIODICA:

### Using MATLAB installation

If a computer has an installed MATLAB, then one can specify the following option in the <a href="https://github.com/LabBandSB/BIODICA/blob/master/config">config</a> file (path to MATLAB bin folder), e.g.

    MATLABFolder = C:\Matlab\bin

manually, or, through the GUI interface:

<img src="https://raw.githubusercontent.com/LabBandSB/BIODICA/master/doc/images/setMatlabFolder.png"/>

### Using MATLAB RunTime (Windows or Linux)

This option is automatically considered if the *MATLABFolder* option in the *config* file is left empty and *UseDocker* option is set to *false*.

The user has responsibility then to download and configure the MATLAB RunTime library, specify if necessary the path to the Runtime library files such that the executables in *bin/doICA/* folder could be run without "library not found" message. Under Windows, the installer will take care of this automatically, while under Linux it can require some setting of the environment variables.

Windows: <a href="https://fr.mathworks.com/supportfiles/downloads/R2015a/deployment_files/R2015a/installers/win64/MCR_R2015a_win64_installer.exe">Link to the corresponding version of MATLAB Runtime (version 8.5, 64 bit)</a>

Linux: <a href="https://fr.mathworks.com/supportfiles/MCR_Runtime/R2013a/MCR_R2013a_glnxa64_installer.zip">Link to the corresponding version of MATLAB Runtime (version 8.1, 64 bit)</a>

### Using Docker

In order to avoid configuring MATLAB RunTime, an easier solution is use *docker*. In this case, <a href="https://www.docker.com/">docker</a> must be installed on the computer, and you should be able to execute from command line

    docker pull auranic/biodica

After, the option *UseDocker* should be set to *true* in the config file

    UseDocker = true

manually, or, through the GUI interface:

<img src="https://raw.githubusercontent.com/LabBandSB/BIODICA/master/doc/images/setUsingDocker.png"/>

Note that *docker* can be used under Windows only starting from <a href="https://www.microsoft.com/store/b/windows">Windows 10 Professional</a> version.