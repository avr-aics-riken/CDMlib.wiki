Cartesian Data Management library provides following functions for the Cartesian and Non-Uniform Cartesian data structure.
  - Management of distributed files
  - Restart from previous calculated data (standard)
  - Restart from previous calculated data of the number of different process
  - Restart from previous coarse data with interpolation
  - Staging helper
  - File converter (sph, bov, plot3d -> avs, vtk,..)


Contributors
------------
- Kenji Ono
- Yasuhiro Kawashima
- Eri Takebe
- Yoichi Tanaka

Copyright
---------
Copyright (c) 2013-2014 Advanced Institute for Computational Science, RIKEN.
All rights reserved.

License
-------
BSD (2-clause) license

Software Requirement
--------------------
- MPI library
- Text parser library

Release
-------
- reset master branch to a8c040e `2015-01-31`
 - Latest autotools version
 - Make Cmake branch
 - snapshot of previous master => master_bak

- Version 0.2.0   `2014-10-19`
 - Plot3d format

- Version 0.1.0   `2014-09-17`
 - Initial release, equivalent to CIOlib-1.5.8