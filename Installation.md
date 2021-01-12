[<< Home](https://github.com/kuangdai/AxiSEM-3D/wiki)


**Table of Contents**
- [Overview](#overview)
- [The mesher](#the-mesher)
- [The solver](#the-solver)
  * [1. Installing dependencies](#1-installing-dependencies)
  * [2. Building AxiSEM3D](#2-building-axisem3d)
  * [3. Complete examples](#3-complete-examples)
- [Tools for pre- and post-processing](#tools-for-pre--and-post-processing)
- [Input Files: sources]


# Overview

The installation of AxiSEM3D includes three parts: 
* the mesher
* the solver
* a few tools for pre- and post-processing


**System requirements**:
* unix-like operation system (Linux, MacOS)
* a C++ compiler supporting C++17 standard (GCC 7; Intel C++ 19; check [C++ compiler support](https://en.cppreference.com/w/cpp/compiler_support))
* common development tools: python, pip, conda ([Anaconda](https://docs.anaconda.com/anaconda/install/) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html)), cmake (3.12 or above), wget, git
* MPI (a serial build can be made but not that useful) 


# The mesher

## 1. Introduction

AxiSEM3D makes use of the stand-alone mesher [SalvusMeshLite](https://gitlab.com/Salvus/SalvusMeshLite). Remember that all AxiSEM3D meshes are two-dimensional (i.e. flat) and use a one-dimensional seismic profile (i.e. there is no lateral variation in seismic parameters across the mesh) - 3D features are added in separately from the mesh.

You can visualise the meshes you create in python, but it is easier to use [Paraview](https://www.paraview.org) - which you can download for free. More on this later. 

The mesher is extremely efficient, and you should be able to produce fine meshes, even on a global scale, using a laptop or desktop computer. There is therefore no need to install the mesher on your HPC architecture; rather you can just copy across the finished mesh (which will be saved as an `exodus` (.e) file. 

## 2. Installing Salvus Mesher Lite

The easiest way to install Salvus Mesher Lite is using `pip` via the command line:
```bash
pip install https://gitlab.com/Salvus/SalvusMeshLite/-/archive/master/SalvusMeshLite-master.zip
```
The mesher can efficiently generate large-scale meshes on a laptop. No need to install it on an HPC cluster.

Verify the installation by
```bash
python -m salvus_mesh_lite.interface -h
```
This will display all the arguments you can pass to the mesher. 

## 3. The two different types of AxiSEM3D meshes

Typing the line above should show you two available commands within the mesher which are relevant to AxiSEM3D: `AxiSEM` and `AxiSEMCartesian`. These are the two types of meshes that are compatible with AxiSEM3D: a global mesh (i.e. one that uses a curved geometry) and a cartesian one (which can have curvature on the surface, but is not designed for global-scale use). You can read the AxiSEM3D papers for more details on the differences between these meshes, but here we will focus on how to use them. 

## 4. Background Files (.bm)

As mentioned earlier, creating a mesh requires a model file. These are saved in a plain text format which we denote .bm (for background model). At the simplest level, the .bm file just needs to contain the variation of seismic parameters (density, v_p and v_s) with depth, or equivalently, radius. You can edit .bm files using any old text editor, but you might find Visual Studio's functionality useful for this, if you already have it installed. 

The first five lines of the .bm file contain header information (ignore bullet points): 

* NAME - states what the model is called. You can set this however you like 
* ANELASTIC - states whether the model contains attenuation in the .bm file [T/F or True/False]
* ANISOTROPIC - states whether your model contains seismic anisotropy in the .bm file [T/F or True/False]
* UNITS - states the units of parameters. [Metres/kilometres]
* COLUMNS - a list of column headers. [At the very least, should include radius or depth, vp, vs, and rho (density)]

Note that your file must be consistent: if you create or use a .bm file with `ANISOTROPIC` and `ANELASTIC` set to `T` (i.e. your model is both attenuating and non-isotropic), you need to include the correct column headers and correct corresponding values. This means that an model with `ANISOTROPIC = T` must have values for vpv and vsv as well as vph and vsh. Similarly, if you set `ANELASTIC' to 'T', make sure to include 'QKa' (Q_Kappa), 'QMu', and 'eta' in your column headers and seismic profiles. If you do not do this, and try and generate a mesh for which the headers and columns are inconsistent, the mesher will throw an error. 

Here's an example of a martian .bm file which is both attenuating and anisotropic: 

* NAME SEIS_shallow_layer
* ANELASTIC T
* ANISOTROPIC T
* UNITS m

|COLUMNS |radius |rho| vpv |vsv |qka| qmu |vph |vsh| eta|
|--- |--- |---| --- |--- |---| --- |--- |---| ---|
|| 0. | 6776.00 |5635.00 |0.00 |57822.0 | 143.0 |5935.00  | 0.00 |1.00000|
|| 19303.| 6776.00| 5635.00 |0.00| 57822.0|  143.0 |5935.00  | 0.00| 1.00000|
||38607.| 6776.00 |5635.00|0.00 |57822.0 | 143.0 |5935.00  | 0.00 |1.00000|

If you want to include fluid regions, you just do this by setting the v_s values to be zero. You can have fluid layers at the surface if you are running simulations with, for example, an ocean. This example has only three rows (from 0 to 38km, i.e. all within the martian core), but you can have many thousands of rows, if you so wish. The mesher will interpolate seismic parameters between your given values, and design an appropriate mesh. 

Note that in a .bm file, discontinuities are designated by a two consecutive lines with the same radius/depth value, but different entries in some or all of the other columns. This will place an element boundary at exactly the discontinuity location. You may, for certain purposes, wish to force an element boundary into a certain radius in the mesh. To do this, just repeat a line, but keep the radius/depth value the same. 

There are other formats that you can save your .bm file in, but we'll stick to this one here because it's the easiest to understanding. Note, on some systems, you may get mesher errors if you do not indent all the rows containing numerical values by two leading tab spaces.  

## 5. Generating meshes

In general, generating the mesh is not time consuming. Higher-resolution (smaller period) meshes do take longer to generate though, so whilst you are learning, let's stick to periods of 50 seconds for efficiency. 

```bash
python -m salvus_mesh_lite.interface AxiSEM -h
```

or 

```bash
python -m salvus_mesh_lite.interface AxiSEMCartesian -h
```


Will give you all the options that your mesh can take. Most of these are not relevant to the casual user, but those that you will want to know about are below. Example usage is given in square brackets (discount the brackets themselves). 

* --output_filename : the name you want your mesh to have [my_mesh_50s.e]
* --basic.period : what it says on the tin! In seconds [50]
* --basic.model : the name of your .bm file [my_model.bm] or the full path [users/ben/mesh/my_model.bm]. 
* --attenuation.frequencies: for most global-scale earth-like purposes, you don't need to change this. However, if you are running high-frequency simulations on small bodies (e.g. asteroids), and want attenuation, you need to change the attenuation bands. The default corner frequencies are 0.001 Hz and 1 Hz (1 second to 1000 seconds), but make sure your mesh frequency is well within this band. If you want to simulate at 100 Hz, obviously you will need to make these frequencies more suitable [10,1000]. Alternatively, you can set `--attenuation.auto_band` to true and the code will work this out for you. 
* --spherical.min_radius : if you want to only simulate the upper layers of a planet, you can change the minimum radius. The default minimum radius is 0 (i.e you get the whole planet), but you can change this if you want - just make sure your column header is `RADIUS` if you do! 

For spherical meshes, you might also sometimes want to change: 

* --chunk2D.max_colatitude : if you only want to simulate a chunk of the planet, say 45 degrees, just reduce this from its default of 180. Note that this angle is the angle of the flat mesh that's included: a 45 degree mesh, when used in a simulation, will span 90 degrees of the surface (because the 2D mesh is effectively rotated about the source, which is at the north pole). 

For cartesian meshes, you'll also need to set: 

* --cartesian2Daxisem.x  : the horizontal dimensions of the mesh, in kilometres
* --cartesian2Daxisem.min_z : the 'depth' you want the mesh to go down to. The default is the deepest discontinuity in the model. The units will depend on the units you've used in your .bm file. 

Some things should not be altered: 

* --attenuation.number_of_linear_solids is a particularly important one: the default quadrature order in AxiSEM3D's solver (4) will only work if this is set to 5. 
* --spherical.ellipticity : AxiSEM3D can handle ellipticity, but it is not set here, rather in the inparam.model file. 
* --generate_plots : this is a very slow, inefficient and unhelpful way to use meshes. Use paraview instead. 

## 6. Checking and debugging meshes

It's generally worth checking a mesh before using it, especially if it's going into an HPC queue where you can't run in interactive mode to check that it's been read in properly. As mentioned before, [Paraview](https://www.paraview.org) is the best tool to use. 

When you open your mesh in paraview, you should see a list of variables stored on the mesh. Some are global (e.g. radius), whilst others are local (e.g. timestep, dt). Select the ones you want to view, and click 'apply'. Then, in the drop-down menu in the overhead toolbar, select the variable you want to see (the default is likely to be something like 'vtkBlockColors'). Then, change representation from 'surface' to 'wireframe' or 'surface with edges'. You should then be able to see your mesh. 

A few things that are worth checking: 

* You have fluid regions where you expect to have them 
* That the minimum resolved period is about what you want it to be, and the timestep is reasonable (this can be hard to judge. 
* You can also check the size of the mesh by overlaying a solid of known size: go to 'Sources' in the uppermost option bar, and select 'disk' or 'box' where you can add an overlay to check sizing. 
* Be aware of ridiculously large aspect rations or skewnesses in your elements. AxiSEM3D can handle things pretty well, but if your elements are very deformed, you may run into stability issues. Very deformed would be an aspect ratio >> 1, for example. 

In addition to the errors we've already discussed, one common issue when dealing with strong velocity contrasts is for the mesh refinement to fail. You will get a warning from the mesher here, and you can fix it by changing the `--refinement' flags (you might need to play around to get it to work). 

You should bear in mind that just because a mesh is produced, it doesn't mean it will work (or be sensical). For example, if you get your columns in the wrong order in your .bm file, the mesher will happily produce a model with v_s > v_p, but this makes no physical sense and the code will be unstable. Of course, no one's ever done this before, or spent many months trying to find the error... 

## 7. Using your mesh 

Once you've made your mesh and checked it, the next thing to do is to make sure that it's linked properly to the input files for AxiSEM3D. These are described later on, but just make sure you're consistent: file names need to match, if you have attenuation in your mesh, make sure it's also on in the solver input files, and so on. 



# The solver

The AxiSEM3D solver is built on top of several popular numerical libraries. In [Section 1](#1-installing-dependencies) and [Section 2](#2-https://github.com/kuangdai/AxiSEM-3D/wiki/_newbuilding-axisem3d), we will guide you to install these libraries and build AxiSEM3D using `cmake`. In [Section 3](#3-complete-examples), three complete examples will be provided. If you are familiar with `cmake` and `module` (the package-management system on most HPC clusters), you can directly move to [Section 3](#3-complete-examples) and adapt the installation scripts referring to [Table 1](#table-1-axisem3d-dependencies) and [Table 2](#table-2-cmake-arguments-for-axisem3d).


## 1. Installing dependencies

AxiSEM3D uses the following numerical libraries:

##### Table 1: AxiSEM3D dependencies

Name|Role|Minimum version|Note
--- | --- | ---|---
[Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page) | linear algebra | 3.3.9 | The latest stable release 3.3.7 (up to July 2020) is insufficient.
[Boost](https://www.boost.org/) | C++ helpers | 1.73.0 | AxiSEM3D only uses some of its header-only modules.
[FFTW](http://www.fftw.org/) | fast Fourier transform | 3.3.8 | Both single- and double-precision builds are required.
[Metis](http://glaros.dtc.umn.edu/gkhome/metis/metis/overview) | mesh partitioning | 5.1.0 | Both 32- and 64-bit builds are acceptable.
[NetCDF](https://www.unidata.ucar.edu/software/netcdf/docs/index.html) | efficient multi-dimensional I/O | 4.4.1 | A parallel build is supported but not mandatory.



### 1.1. Eigen and Boost

Eigen and Boost are header-only libraries, so all we need to do is to download the source code. The following lines will download *eigen-master/* and *boost_1_73_0/* under *$HOME/AxiSEM3D_2020/dependencies/*:

```bash
# create and cd into a top-level working directory
export AxiSEM3D_WORK_DIR=$HOME/AxiSEM3D_2020
mkdir -p $AxiSEM3D_WORK_DIR && cd $_

# create a dependency directory
mkdir -p dependencies
# download Eigen if not exists
[ ! -d ./dependencies/eigen-master ] && \
wget -c https://gitlab.com/libeigen/eigen/-/archive/master/eigen-master.tar.bz2 -O - | tar -jx -C ./dependencies
# download Boost if not exists
[ ! -d ./dependencies/boost_1_73_0 ] && \
wget -c https://dl.bintray.com/boostorg/release/1.73.0/source/boost_1_73_0.tar.bz2 -O - | tar -jx -C ./dependencies
```

**NOTE**: 
* AxiSEM3D requires Eigen 3.3.9 or above, but the latest stable release is 3.3.8 (up to Dec 1, 2020). Therefore, the above steps are essential even you have installed Eigen before. 
* **Due to the constant development of Eigen 3.3.9, its master branch on GitLab may cause installation issues off and on. If you encounter an error during compiling, please replace the repo address (https://gitlab.com/libeigen/eigen/-/archive/master/eigen-master.tar.bz2) with my own stable version (https://github.com/kuangdai/AxiSEM-3D/files/5476700/eigen-master.zip).**


### 1.2. FFTW, Metis and NetCDF
On a local laptop or workstation, FFTW, Metis and NetCDF can be easily installed using `conda`:

```bash
# install FFTW
conda install -c conda-forge fftw
# install Metis
conda install -c anaconda metis
# install NetCDF
conda install -c anaconda netcdf4
```

On an HPC cluster, it is very likely that these popular packages have been installed. Packages are usually managed by `module`. To browse available packages and versions:
```bash
# show available packages
module avail
# show available versions of FFTW
module avail fftw
```

To load a required package, for example, FFTW:
```bash
# load the default FFTW
module load fftw
# load a specific version of FFTW
module load fftw/3.3.8
```

If a required package is missing (hard to believe), you may 
1. turn to admin for help;
2. install it by `conda` (many clusters allow users to install their own [Anaconda](https://docs.anaconda.com/anaconda/install/) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html));
3. install it from scratch (see instructions for [FFTW](http://www.fftw.org/fftw3_doc/Installation-on-Unix.html), [Metis](http://glaros.dtc.umn.edu/gkhome/metis/metis/download) and [NetCDF](https://www.unidata.ucar.edu/software/netcdf/docs/getting_and_building_netcdf.html)).

**NOTE**: The modules loaded at the building stage are usually required at the running stage as well.




## 2. Building AxiSEM3D

### 2.1. Download the code
```bash
# still under the top-level working directory
# download AxiSEM3D if not exists
[ ! -d ./AxiSEM3D ] && \
git clone https://github.com/kuangdai/AxiSEM-3D.git AxiSEM3D
# synchronize to github
git -C AxiSEM3D pull
```

### 2.2. Configure by `cmake`
First, we create a *build/* directory. Because *build/* must be emptied every time before redoing `cmake`, it is good practice to put nothing under it except those automatically generated by `cmake` and `make`.

```bash
# still under the top-level working directory
# create and cd into build
mkdir -p build && cd $_
```

Next, run `cmake`, for example, when FFTW, Metis and NetCDF are installed by `conda`:
```bash
# find conda path via the executable
export conda_path=$(dirname $(dirname $(which conda)))

# cmake
rm -rf ./* && cmake -Dcxx=mpicxx \
-Deigen=$AxiSEM3D_WORK_DIR/dependencies/eigen-master \
-Dboost=$AxiSEM3D_WORK_DIR/dependencies/boost_1_73_0 \
-Dfftw=$conda_path -Dmetis=$conda_path -Dnetcdf=$conda_path \
../AxiSEM3D/SOLVER/
```

The following arguments can be passed to `cmake` using `-D` (defining a variable in `cmake`):

##### Table 2: `cmake` arguments for AxiSEM3D
Argument|Role|Default|Note
--- | --- | ---|---
cxx| C++ compiler | g++ | Must support C++17.
flags|compiler flags | empty | If presented, they will overwrite the flags automatically determined by `cmake`. Different systems and compilers may require different flags.
links | additional link options | empty | For example, `-lcurl` will be required if NetCDF has been built statically with remote client support.
eigen, boost, fftw, metis, netcdf| paths of the dependencies | empty | Such a path should contain both *lib/* and *include/*. To locate the path of a package managed by `module`, use `module show` (e.g., `module show fftw`).
hdf5 | path of HDF5 | empty | If NetCDF has been built as a static library, linking will fail with missing `_H5_` symbols. In that case, `-Dhdf5` must be presented, pointing to the HDF5 library used to build NetCDF.
par_netcdf | invoke parallel NetCDF | false | Parallel NetCDF is supported but not mandatory because of its tricky installation.
npol|polynomial order of spectral elements |4| It must be an integer from 1 to 8. 
double | to compile the solver in double precision | false |Using double precision doubles runtime memory and output size but affects performance only slightly on a modern 64-bit architecture.

These arguments can be hardcoded in *AxiSEM3D/SOLVER/CMakeLists.txt* (unrecommended). Upon a successful `cmake`, a summary will be displayed. Check this summary closely and make sure that the compiler, the flags and the dependencies have been correctly set.

### 2.3. Compile and link by `make`
To compile and link AxiSEM3D:
```bash
# -j8 means using 8 threads to accelerate compiling
make -j8
```
Finally, you can verify the executable:
```bash
# the number of processors can be arbitrary
mpirun -np 4 ./axisem3d
```
If you see an error message saying *missing input directory*, it means that AxiSEM3D has been successfully built. On a cluster, you may need to acquire resource before executing `mpirun`.


## 3. Complete examples
Here we provide three examples, the first for a laptop or workstation with `conda` and the other two for HPC clusters. These examples encompass the complete installation process:
1. downloading dependencies and AxiSEM3D
2. environment setup
3. building AxiSEM3D

On a cluster, the major complexity comes from environment setup, such as 
* defining environment variables
* loading a compiler suite and its compatible modules
* using the correct compiler flags and link options

Detailed instructions can usually be found in the user manual of the cluster.

### 3.1. Download Eigen, Boost and AxiSEM3D

This is the first step shared by all the examples:
```bash
#!/bin/bash
# download_Eigen_Boost_AxiSEM3D.sh

# create and cd into a top-level working directory
export AxiSEM3D_WORK_DIR=$HOME/AxiSEM3D_2020
mkdir -p $AxiSEM3D_WORK_DIR && cd $_

# create a dependency directory
mkdir -p dependencies
# download Eigen if not exists
[ ! -d ./dependencies/eigen-master ] && \
wget -c https://gitlab.com/libeigen/eigen/-/archive/master/eigen-master.tar.bz2 -O - | tar -jx -C ./dependencies
# download Boost if not exists
[ ! -d ./dependencies/boost_1_73_0 ] && \
wget -c https://dl.bintray.com/boostorg/release/1.73.0/source/boost_1_73_0.tar.bz2 -O - | tar -jx -C ./dependencies

# download AxiSEM3D if not exists
[ ! -d ./AxiSEM3D ] && \
git clone https://github.com/kuangdai/AxiSEM-3D.git AxiSEM3D
# synchronize to github
git -C AxiSEM3D pull
``` 

**NOTE**: **Due to the constant development of Eigen 3.3.9, its master branch on GitLab may cause installation issues off and on. If you encounter an error during compiling, please replace the repo address (https://gitlab.com/libeigen/eigen/-/archive/master/eigen-master.tar.bz2) with my own stable version (https://github.com/kuangdai/AxiSEM-3D/files/5476700/eigen-master.zip).**

### 3.2. A laptop or workstation with `conda` (using GCC):
* Install FFTW, Metis and NetCDF
```bash
#!/bin/bash
# install_FFTW_Metis_NetCDF_conda.sh

# -y stops conda to ask for confirmation
conda install -c conda-forge -y fftw
conda install -c anaconda -y metis
conda install -c anaconda -y netcdf4
```

* Build AxiSEM3D
```bash
#!/bin/bash
# build_AxiSEM3D_conda.sh

# go to the top-level working directory
export AxiSEM3D_WORK_DIR=$HOME/AxiSEM3D_2020
cd $AxiSEM3D_WORK_DIR

# create and cd into build
mkdir -p build && cd $_

# find conda path via the executable
export conda_path=$(dirname $(dirname $(which conda)))

# cmake
rm -rf ./* && cmake -Dcxx=mpicxx \
-Deigen=$AxiSEM3D_WORK_DIR/dependencies/eigen-master \
-Dboost=$AxiSEM3D_WORK_DIR/dependencies/boost_1_73_0 \
-Dfftw=$conda_path -Dmetis=$conda_path -Dnetcdf=$conda_path \
../AxiSEM3D/SOLVER/

# make
make -j8
```

### 3.3. The UK National Supercomputing Service [ARCHER](https://www.archer.ac.uk/) (using GCC):

* Environment setup

```bash
#!/bin/bash
# setenv_AxiSEM3D_ARCHER.sh

# environment modules and variables
module switch PrgEnv-cray PrgEnv-gnu
module switch gcc gcc/7.3.0
module load cmake/3.16.0
export CRAYPE_LINK_TYPE=dynamic

# modules required by AxiSEM3D
module load fftw
module load metis
module load cray-netcdf/4.6.1.3
# On ARCHER, HDF5 is handled by compiler wrappers;
# users only need to load the right version
module load cray-hdf5/1.10.2.0
```

**NOTE**: Up to August 2020, the newest FFTW on ARCHER is 3.3.4.11. This version has a SIMD alignment issue (causing segfault) when double precision is used. Install FFTW 3.3.8 (e.g., with `conda install fftw`) if you want to build AxiSEM3D in double precision. In this example, we use the built-in FFTW and single precision.



* Build AxiSEM3D

```bash
#!/bin/bash
# build_AxiSEM3D_ARCHER.sh

# go to the top-level working directory
export AxiSEM3D_WORK_DIR=$HOME/AxiSEM3D_2020
cd $AxiSEM3D_WORK_DIR

# create and cd into build
mkdir -p build && cd $_

# cmake
# 1) FFTW, Metis and NetCDF paths are found by 'module show'
# 2) -fPIC is required by the system
rm -rf ./* && cmake -Dcxx=CC \
-Dflags="-O3 -DNDEBUG -fPIC" \
-Deigen=$AxiSEM3D_WORK_DIR/dependencies/eigen-master \
-Dboost=$AxiSEM3D_WORK_DIR/dependencies/boost_1_73_0 \
-Dfftw=/opt/cray/fftw/3.3.4.11/ivybridge \
-Dmetis=/work/y07/y07/cse/metis/5.1.0_build2 \
-Dnetcdf=/opt/cray/netcdf/4.6.1.3/GNU/7.1 \
../AxiSEM3D/SOLVER/

# make
make -j8
```



### 3.4. Cambridge Service for Data Driven Discovery [CSD3](https://docs.hpc.cam.ac.uk/hpc/) (using Intel C++):
* Environment setup

```bash
#!/bin/bash
# setenv_AxiSEM3D_CSD3.sh

# environment modules
module load intel/bundles/complib/2019.3
module load gcc-7.2.0-gcc-4.8.5-pqn7o2k
module load cmake-3.12.0-intel-17.0.4-donirfx

# modules required by AxiSEM3D
module load fftw-3.3.6-pl2-intel-17.0.4-qssvkuw
module load metis-5.1.0-intel-17.0.4-r6z4bz6
module load netcdf-4.4.1.1-intel-17.0.4-zysrbqw
```
**NOTE**: This script must also be called by the job-submission script (the one sent by `squeue`).

* Build AxiSEM3D

```bash
#!/bin/bash
# build_AxiSEM3D_CSD3.sh

# go to the top-level working directory
export AxiSEM3D_WORK_DIR=$HOME/AxiSEM3D_2020
cd $AxiSEM3D_WORK_DIR

# create and cd into build
mkdir -p build && cd $_

# cmake
# 1) FFTW, Metis and NetCDF paths are found by 'module show'
# 2) -xMIC-AVX512 is required on KNL partition; 
#    use -xCORE-AVX512 for skylake and -xCORE-AVX2 for pascal
# 3) -DEIGEN_USE_MKL_ALL asks Eigen to use Intel MKL, and the
#    link options required by MKL are sent by -Dlinks;
#    remove -DEIGEN_USE_MKL_ALL and -Dlinks to disable MKL
rm -rf ./* && cmake -Dcxx=mpicxx \
-Dflags="-O3 -DNDEBUG -xMIC-AVX512 -DEIGEN_USE_MKL_ALL" \
-Dlinks="-L${MKLROOT}/lib/intel64 -lmkl_intel_lp64 -lmkl_sequential -lmkl_core -lpthread -lm -ldl" \
-Deigen=$AxiSEM3D_WORK_DIR/dependencies/eigen-master \
-Dboost=$AxiSEM3D_WORK_DIR/dependencies/boost_1_73_0 \
-Dfftw=/usr/local/software/spack/spack-0.11.2/opt/spack/linux-rhel7-x86_64/intel-17.0.4/fftw-3.3.6-pl2-qssvkuwklbyukyc5bx33wjosyzxreqwc \
-Dmetis=/usr/local/software/spack/spack-0.11.2/opt/spack/linux-rhel7-x86_64/intel-17.0.4/metis-5.1.0-r6z4bz6frgdd7flrrmoyxccliij5fwm7 \
-Dnetcdf=/usr/local/software/spack/spack-0.11.2/opt/spack/linux-rhel7-x86_64/intel-17.0.4/netcdf-4.4.1.1-zysrbqwgar43zq7pisurzuhnk6iix3bf \
../AxiSEM3D/SOLVER/

# make
make -j8
```


# Tools for pre- and post-processing

In this wiki-manual and the examples under *AxiSEM3D/examples*, we will mainly use python (Jupyter Notebook) to demonstrate pre-processing (e.g., preparing 3D models) and post-processing (e.g., processing and plotting waveforms and animating wavefields). 

Most of the tools listed here can be easily installed with `conda`. They can be installed later when demanded. 


Name|Role|Installation
--- | --- | ---
[Obspy](https://docs.obspy.org/) | waveform processing | conda install -c conda-forge obspy
[netcdf4-python](https://unidata.github.io/netcdf4-python/netCDF4/index.html) | python interface to NetCDF (basic)| conda install -c anaconda netcdf4
[xarray](http://xarray.pydata.org/en/stable/) | python interface to NetCDF (advanced) | conda install -c anaconda xarray
[Basemap](https://matplotlib.org/basemap/) | drawing maps with python | conda install -c anaconda basemap
[pyvtk](http://cens.ioc.ee/projects/pyvtk/) | wavefield animation | conda install -c conda-forge pyvtk
[ffmpeg](https://ffmpeg.org/) | wavefield animation | conda install -c conda-forge ffmpeg
[Paraview](https://www.paraview.org/) | model visualization and wavefield animation | [https://www.paraview.org/download/](https://www.paraview.org/download/)

# Input files: sources 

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