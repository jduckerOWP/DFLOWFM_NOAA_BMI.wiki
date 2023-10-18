# DFLOWFM 

The hydrodynamic module D-Flow Flexible Mesh (D-Flow FM) which is part of the Delft3D Flexible Mesh Suite or D-HYDRO Suite. This module is part of several Modelling suites, released by Deltares as Deltares Systems or Dutch Delta Systems. These modelling suites are build with use of the Delta Shell framework.

# Documentation

The manual may be found on the [Deltares website](https://content.oss.deltares.nl/delft3dfm2d3d/D-Flow_FM_User_Manual.pdf), which states in-depth documentation of the model setup, physics, tutorials, and build systems required for compilation.

# Building DFLOWFM

Windows:

build.bat
Execute "build.bat --help" to show the usage
Currently used as default build process: "build.bat all -vs 2019 -ifort 21"
This will execute "Microsoft_VisualStudio\vcvarsall.bat". When using other versions, modifications will be needed.


Linux:

build.sh
Execute "./build.sh --help" to show the usage
Currently used as default build process: "./build.sh all --compiler intel21"
This will execute "src/setenv.sh" on Deltares systems. On other systems, the environment must be prepared upfront.


Alternative: without build-script (Windows and Linux)
See ...\src\cmake\README
WARNING: When building without build-script, the collection of the resulting binaries will need attention

More information:

Delft3D FM suite: https://oss.deltares.nl/web/delft3dfm/get-started

Delft3D 4  suite: https://oss.deltares.nl/web/delft3d/get-started