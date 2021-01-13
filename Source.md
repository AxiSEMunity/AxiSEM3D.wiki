
Sources! Perhaps the most important bit of the code. The relevant input files for this section are `input/inparam.source.yaml'. 

Full details on how the source-time functions work in AxiSEM3D are given in the release papers, but just bear in mind that these are very subtly different from those you might have used in other codes (e.g. SPECFEM). 

Let's look through each of the sections in the yaml file. 

## 1. Time Axis

This sets the length of your simulation, the timestep (if you want to set it manually), the Courant number, and the integrator type. The descriptions in the file are pretty comprehensive, a casual user will only need to change the record length. Note that the simulation will be slightly longer than record_length, due to the 'ramp-up' of the source time function at the start. You can shift or crop the end result if this is a problem, or use a delta function source (described below) which will minimise the amount of extra added time. 

## 2. Sources 

Here, you can set the number of sources you want to use. Using no source is only recommended for efficiency/scaling tests, as without a source, nothing happens, and your wiggly lines become flat. The input files are relatively self-explanatory, and most users will be concerned only with the choice of source location and source-time function shape/duration.

Your source can be either a zeroth, first, or second rank tensor: corresponding to an isotropic pressure source, a point force vector, or a full moment tensor. Bear in mind that the moment tensor follows the `CMTSOLUTION` convention, which uses the non-SI unit of dyne-centimetres. 

You can also choose whether to use a Gaussian source time function, or a user-defined one that you want to read in using `StreamSTF` or `netCDF_STF`. If you want to use a delta function, set the half-duration to zero (the code will define the half duration as being 5 x dt, which is much less than the mesh period). For some purposes (e.g. wavefield visualisation), you need to set the source-time function parameters before you do the simulation. For 'ordinary' seismograms, it's fine to use a delta-function source and deal with the rest in post-processing through a convolution. 



[<< Home](https://github.com/kuangdai/AxiSEM-3D/wiki)