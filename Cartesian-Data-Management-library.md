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
- Version 0.2.0   `2014-10-19`
 - Plot3d format

- Version 0.1.0   `2014-09-17`
 - Initial release, equivalent to CIOlib-1.5.8

Branch 
------
IntervalManager
- from Version 1.3.8 `2013-10-12`
 - separates cio_Interval_Mngr class from cio_DFI class