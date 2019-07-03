# 1. Download

### Non-GIT users:

1. Click the "Code" tab in the GitHub toolbar at the top of this page  
2. Click the green "Clone or Download" button on the right-hand side of the "Code" tab page  
3. Select "Download ZIP"
### Git Users

Clone the repository in a directory on your computer  
git clone https://github.com/grtensor/grtensor.git

# 2. Setup

GRTensorIII is downloaded as a package in the lib/ directory of the Maple project. This lib directory needs to be included in your Maple library path.  This can be done one of two ways:

1. In a Maple session (each worksheet is considered a session) you change the path to the directory on your system with a command like:

libname := libname,"/User/peter/maple/grtensor/lib";  

For Windows users (DOUBLE backslashes!!):

libname := libname, "D:\\grtensor\\released\\grt3\\lib" 

If the library is not found the cryptic error message will say something like: "with expects it's first argument to be of type...."

2. Alternately, this command can be placed in the Maple init file in the home directory on your computer.  
See [Maple Init File](https://www.maplesoft.com/support/help/maple/view.aspx?path=worksheet/reference/initialization)

GRIII can then be loaded via:

_with(grtensor);_

And the output will be:

                        "GRTensor III"

  _"Copyright 2016, Peter Musgrave, Denis Pollney, Kayll Lake"_

                        "grtensor.org"

_[autoalias, gralter, grcalc, grcalcalter, grcomponent, grdebug,_

  _grdef, grdisplay, grinit, grload, grloaddef, grmap, groptions,_

  _grsavedef, grtestinput, makeg, nptetrad, qload]_

It is then useful to ensure you have a suitable path set for loading and saving metrics. This is controlled by the global variable _grOptionMetricPath_. The current option settings are displayed with the command _groptions()_;. The grtensor distribution includes a directory with some useful metrics in _metrics/_.

_grOptionMetricPath_ can be configured by assignment in the Maple session or set in your _.mapleinit file_.

GRTensorIII contains a new option variable grOptionMapletInput (default _true_). More recent Maple releases have made dialog box input the default mode. The interactive routines in GRTensorIII now use these dialogs by default. If this is not desired, set this option variable to _false_. See _?groptions_ for a description of all the options for GRTensorIII.
