1. [ Introduction ](#intro)
2. [ Volumetric Models ](#vol)
3. [ Geometric Models ](#geo)
4. [ Ocean Load ](#ol)
5. [ Absorbing Boundaries ](#abc)
6. [ Debugging 3D Models ](#bug)

<a name="intro"></a>
## 1. Introduction
This section is a guide to the full 3D capabilities of AxiSEM3D, which go beyond the options available via the 2D mesh. All 3D functions are accessed via the *inparam.model.yaml* file. Input files must be provided in NetCDF format (.nc file extension) and examples of such input files are available in the *examples* folder. Both Python and MATLAB are capable of reading and creating NetCDF files. The *inparam.model.yaml* file offers a range of options for input coordinate systems, such that manual coordinate conversions are most likely not necessary. 

AxiSEM3D differentiates between two types of 3D models: volumetric and geometric. The volumetric model is provided in the form of 3D grid data which contain medium properties of a part of or the entire modeled volume. The mesh geometry remains unchanged by this. Geometric models, on the other hand, can be used to impose undulations on the mesh. This facilitates the simulation of non-horizontal solid-fluid interfaces, and strong velocity contrasts can be modeled accurately.

Ellipticity is a hard coded special case of a geometric model. It is also possible to enable Ellipticity as part of the coordinate transform without deforming the mesh.

It is not possible to use a volumetric model to impose a solid medium onto a region which is fluid in the 2D mesh or vice versa. All fluid and/or solid regions currently need to be continuous. However, AxiSEM3D offers a 3D ocean load function which allows approximate modeling of discontinuous oceans and continents.

Sufficient azimuthal sampling is crucial for the proper modeling of 3D media. It is therefore highly recommended to read the Nr Field section before running a big simulation with 3D models.

<a name="vol"></a>
## 2. Volumetric Models
The 3D medium simulated by AxiSEM3D has the shape of a body of revolution with the cross section prescribed by the 2D mesh. Using a local-scale simulation as an example: if the 3D input model is given in Cartesian coordinates, i.e. by nature in shape of a cuboid, AxiSEM3D only reads the subset of this model which fits into the cylinder which is being simulated. 3D models which are smaller than the simulated volume may also be used. In this case regions not covered by the 3D model are filled in with the background model given in the 2D mesh.

The medium properties which can be set using volumetric models are:
* homogeneous: "VS", "VP", "RHO"
* transversely isotropic: "VSV", "VSH", "VPV", "VPH", "ETA"
* fully anisotropic: (this is the stiffness tensor in voigt notation; all components must be provided)

    "C11", "C12", "C13", "C14", "C15", "C16", 
    
    "C22", "C23", "C24", "C25",  "C26", 
    
    "C33", "C34", "C35",  "C36", 
    
    "C44", "C45",  "C46", 
    
    "C55",  "C56", 
    
    "C66" 

Most options of the *inparam.model.yaml* file should be self-explanatory when looking at the examples provided. However, there are a few options which may require a bit more explanation and these are discussed here:

* *depth_below_solid_surface*: This option is only relevant if there is an ocean or other fluid medium at the free surface and a solid medium below, and if depth is used as a vertical coordinate. In this case, if set to true, depth will be measured as depth below the ocean floor rather than as depth below the ocean surface.

* *data_rank*: This option allows for flexible handling of row-major and column-major input data. AxiSEM3D is written in C++ and hence uses column-major data storage by default. If the input data is also in column-major format (e.g. default python output) the data rank option should be set to *[0,1,2]*. If the data is in row-major format (e.g. default MATLAB and Fortran output) the order needs to be reversed, to *[2,1,0]*. This option also allows the user to easily swap axes if they need to debug their model setup.

* *undulated_geometry*: This option is only relevant if geometric models (including ellipticity) and volumetric models are used at the same time, and it determines the order in which the models are read. As explained in the next section, geometric models effectively deform the mesh. If this option is set to *false*, the volumetric model is read in first and then deformed together with the mesh. If the option if set to *true*, the mesh is deformed first and the volumetric model is read afterwards, such that it is unaffected by the geometric model.

* *whole_element_inplane*: This option is used to make 3D models adhere to the mesh geometry. If it is set to *false*, each point inside an element reads the volumetric model individually. If set to *true*, it is ensured that the model boundaries are placed at the edge of elements. Use this option if a 3D model borders on a solid-fluid boundary or a sharp velocity contrast.

#### A note on efficiency
Before starting the time-loop, AxiSEM3D attempts to locally reduce 3D input models to 1D as well as to decrease the level of anisotropy. Hence, the performance of the simulation is automatically optimised and does not depend on the structure of the input data.

However, large volumetric models are a bottleneck in terms of working memory, since the entire model has to be read once before being distributed to the parallel nodes. If the model can be divided up into separate sections with the meshed background model in between this is highly recommended.

<a name="geo"></a>
## 3. Geometric Models

    under construction

#### A note on efficiency
Two aspects go into optimising a geometric model for efficiency:
1. The smaller the undulation range is, the smaller the "squashed" elements inside the undulation range become. This lowers the required time-step for undulated region in equal measure. And, unless there is a part of the medium requiring even smaller time steps, this makes the run more expensive.
2. When using ACA optimisation (see section on Nr field), undulated ranges require higher azimuthal resolution. So, from an ACA perspective, it would be ideal to keep the ranges as small as possible.

For most 3D geometric models there is hence an optimally efficient size for the undulation range. It is by no means necessary to find this exact range to perform an efficient simulation, but it is worth keeping in mind that there are two competing effects at play.

<a name="ol"></a>
## 4. Ocean Load

    under construction

<a name="abc"></a>
## 5. Absorbing Boundaries
AxiSEM3D features a combination of an absorbing boundary condition (Clayton & Engquist) and a sponge boundary (Kosloff & Kosloff). These boundary conditions can be applied to any desired subset of medium boundaries (top, bottom and right). Note that the left edge does not need absorption as this is the axial boundary which is always placed in the center of the simulated medium.

The Clayton & Engquist boundary is merely an on-off switch and does not affect the model in any way. 

The Kosloff & Kosloff sponge boundary requires a bit of thought: The boundary consists of an attenuating region which extends into the modeled medium. If this affects critical regions of the model, mesh and model have to be expanded as necessary. There are two user-defined input parameters required for the sponge boundary:
1. Boundary width. The effectiveness of the Kosloff & Kosloff boundary scales directly with the boundary width relative to the maximum wavelength within the absorbing region. A noticeable increase of absorption (compared to a model using Clayton & Engquist boundaries alone) can be expected from a sponge boundary width of 2 wavelengths, although the performance of the absorbing boundary is hard to predict and always depends on the model. 99% absorption is reliably achieved at a width of 10 wavelengths. 
2. Maximum attenuating factor. The ideal value for absorption in the sponge has been shown to depend on 3D medium properties, sponge boundary width and other factors. Hence, there is an option to use parsed equations for the maximum attenuation inside the sponge in solid and fluid media. Extensive testing has been conducted to find an optimum attenuation value. The default expressions provided in *inparam.model.yaml* have been shown to work well if the sponge boundary and the Clayton & Engquist boundary are used simultaneously.

#### A note on efficiency
The ABC has poor stability properties under some circumstances. Hence the automatically determined time step (explained in the Sources section) is made smaller if this ABC is detected.

<a name="bug"></a>
## 6. Debugging 3D Models
It is not uncommon to have a working set-up before loading the 3D models, and to have something go terribly wrong as soon as the models are activated. There are many things for users to figure out and it is easy to make a mistake somewhere in the model setup. Most of these mistakes will lead to a (hopefully) self-explanatory error message. But some just lead to an instability after the time-loop has started, leaving it up to the user to find the culprit. It is always a good idea to switch aspects of the 3D model off individually to check where the issue is coming from. Here are some concrete steps on how to proceed further:
* Make sure the stability check interval is set to 1 (in *inparam.advanced.yaml*).
* If the run blows up instantly (i.e. after the second time step), there is most likely a vp/vs ratio < 1 somewhere in the model. This can easily happen if perturbation type volumetric models are used.
* If the run blows up further into the simulation, try lowering the Courant number (in *inparam.source.yaml*).
* If the Courant number is 0.2 or smaller and the run still blows up the issue may be caused by sharp velocity contrasts cutting through the spectral elements. Options to deal with this are:
  1. If possible for the given medium, add geometric models to ensure sharp velocity contrasts coincide with element boundaries.
  2. Apply a bit of smoothing to the model to remove the sharp contrasts. If this is not possible because you need very accurate results, we recommend model homogenization.