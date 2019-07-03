GRTensorIII is a package for the calculation and manipulation of components of tensors and related objects. Rather than focus upon a specific type or method of calculation, the program has been designed to operate efficiently for a wide range of applications and allows the use of a number of different mathematical formalisms. Algorithms are optimized for the individual formalisms and transformations between formalisms has been made simple and intuitive. Additionally, the package allows for customization and expansion with the ability to define new objects, user-defined algorithms, and add-on libraries.

Regardless of the algorithm or formalism used, it is often the case that only certain simplifica- tions applied at a crucial stages can make some problems tractable. For this reason, GRTensorIII has been designed to provide full control of the calculation path and of the simplifications to be performed at each stage. Once a calculation is completed, a variety of commands are available for the manipulation and simplification of results.

In designing the package, emphasis has also been placed on the interface, allowing simple user input, as well as presenting readable output. Metrics and basis vectors are easily defined and can be saved for later use. Calculations are specified in an intuitive manner using a minimal number of commands.

This booklet introduces a number of characteristics and features of the GRTensorIII computer algebra package, emphasizing its input and output facilities, the ability to define new tensor objects, and the ability to use and switch between a number of different formalisms (classical tensor methods, general bases, and null tetrads). This booklet itself is intended only as a brief overview. More detailed information regarding the commands introduced here can be found in Booklets B–F:

 Booklet
* B: Specifying spacetimes
* C: Calculating tensor components
* D: Defining new tensors
* E: Bases and tetrads
* G: Hypersurfaces, Junctions and Shells

Together these articles are intended to serve as both a user’s guide and command reference for the GRTensorIII package. Unfortunately because of this dual purpose, there are some shortfalls in their ability to perform each task: Someone looking for tutorial information might find themselves buried in uninteresting technical points, while experienced users will find some sections overly pedagogic.

It is not intended that the booklets be read linearly from start to finish. To begin, only the information from the first sections of the Specifying spacetimes and Calculating tensor components booklets are needed to perform some sophisticated calculations. Once familiarity with the interface is gained, the ability to define new tensors and build customized libraries, described in Booklet D: Defining new tensors, greatly increase the power of the package. For the first time user, probably the best way to approach the package is to study and execute some of the demonstrations available in the worksheets directory provided with the package, referring to these booklets and the online help as necessary.

Major Releases:

### Release 2.00: Add junction and hypersurface capability.

_GRTensorIII software and documentation is copyright 1994–2016 by the authors. GRTensorIII software and documentation is provided free of charge and without warranty. The authors retain any and all rights to the software known as GRTensorIII and its documentation. GRTensorIII development has been supported by the Natural Science and Engineering Research Council of Canada and the Advisory Research Committee of Queen’s University. MapleV is a trademark of Waterloo Maple Software._

### Release 1.00: GRTensorIII is a adaptation of GRTensorII version 1.50 developed in 1994-1999. It is primarily a refactoring of internal data representation with some updates to the ”modern” Maple environment.

* move all variables inside a scoped Maple package
* include all extension objects from GRII (basic etc.) directly in the main package
* support Maple worksheet dialog based input
* remove some seldom used commands (grloaddef, grsavedef, grloadobj, grsaveobj)
* no changes have been made to the expressions used to define the standard tensor objects

The version of GRTensorIII described in these booklets runs within the Maple environment. It has been tested with Maple 2016 in command line and worksheet mode. We encourage users to check back periodically for new versions of software, documentation, and demonstrations, at http:/github.com/grtensor/grtensor. This represents the ”official” version.

GRTensorIII software is available with documentation and examples from https://github.com/grtensor/grtensor. Source code is available from https://github.com/grtensor/grtensor3src.

Continue on the [Start Up](https://github.com/akwilson19/WKT2000_aw/wiki/Start-Up) page