# MakeDiskPy

MakeDiskPy generates particle initial conditions for isolated, axisymmetric disk galaxy simulations. It writes a Gadget-HDF5 file with the dark matter halo, stellar and gas disks, stellar bulge, and optional central black hole.

- [Run from the command line](User-Guide#command-line-usage) using a JSON configuration.
- [Call the Python API](User-Guide#python-api) from your own script.
- [Read how the generator works](How-It-Works), from the mass model and gravitational field to particle sampling.
- [Inspect the HDF5 output](User-Guide#hdf5-output) for particle groups, dataset shapes, and physical units.
