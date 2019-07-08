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

### In a Maple session change the path to the directory on your system:  
(each worksheet is considered a session)

**Example:**  libname := libname,"/User/peter/maple/grtensor/lib";  
 
If the library is not found Maple will report the cryptic error message: "with expects it's first argument to be of type...."

### Place the path, to your directory, in the Maple init file in the home directory on your computer.  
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

GRTensorIII contains a new option variable grOptionMapletInput (default _true_). More recent Maple releases have made dialog box input the default mode. The interactive routines in GRTensorIII now use these dialogs by default. If this is not desired, set this option variable to _false_. See _?groptions_ for a description of all the options for GRTensorIII.

GRTensor III is now ready to use.  For details on ho two proceed see [Getting Started](https://github.com/akwilson19/WKT2000_aw/wiki/Getting-Started).