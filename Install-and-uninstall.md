## Install

In the root folder of MTEX2Gmsh, just run the following commands:

    Install_MTEX2Gmsh

This function will check that MTEX is installed in MATLAB and will ask you about the location of Gmsh in your system. This location will be stored persistently (if you close MATLAB and re-open it, those informations will remain) as a [custom preference value](https://fr.mathworks.com/help/matlab/ref/setpref.html). Rerun ``Install_MTEX2Gmsh`` if your configuration changes.

## Uninstall
You you have finished with this toolbox, you can uninstall it with:

    Uninstall_MTEX2Gmsh

This will remove MTEX2Gmsh from your default path and remove the related custom preference value.