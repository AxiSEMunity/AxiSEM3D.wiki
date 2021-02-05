
## 1. Introduction

AxiSEM3D makes use of the stand-alone mesher [SalvusMeshLite](https://gitlab.com/Salvus/SalvusMeshLite). Remember that all AxiSEM3D meshes are two-dimensional (i.e. flat) and use a one-dimensional seismic profile (i.e. there is no lateral variation in seismic parameters across the mesh) - 3D features are added in separately from the mesh.

You can visualise the meshes you create in python, but it is easier to use [Paraview](https://www.paraview.org) - which you can download for free. More on this later. 

The mesher is extremely efficient, and you should be able to produce fine meshes, even on a global scale, using a laptop or desktop computer. There is therefore no need to install the mesher on your HPC architecture; rather you can just copy across the finished mesh (which will be saved as an `exodus` (.e) file. 

## 2. Installing Salvus Mesher Lite

The easiest way to install Salvus Mesher Lite is using `pip` via the command line:
```bash
pip install https://gitlab.com/Salvus/SalvusMeshLite/-/archive/master/SalvusMeshLite-master.zip
```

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

Note that in a .bm file, discontinuities are designated by a two consecutive lines with the same radius/depth value, but different entries in some or all of the other columns. This will place an element boundary at exactly the discontinuity location. You may, for certain purposes, wish to force an element boundary into a certain radius in the mesh. To do this, just repeat a line with all entries the same. 

There are other formats that you can save your .bm file in, but we'll stick to this one here because it's the easiest to understand. Note, on some systems, you may get mesher errors if you do not indent all the rows containing numerical values by two leading tab spaces.  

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

**Here's an image of a spherical mesh, visualised using Paraview: **

<img src="https://github.com/kuangdai/AxiSEM-3D/wiki/images/mesh_spherical.jpg" width=600>


## 6. Checking and debugging meshes

It's generally worth checking a mesh before using it, especially if it's going into an HPC queue where you can't run in interactive mode to check that it's been read in properly. As mentioned before, [Paraview](https://www.paraview.org) is the best tool to use. 

When you open your mesh in paraview, you should see a list of variables stored on the mesh. Some are global (e.g. radius), whilst others are local (e.g. timestep, dt). Select the ones you want to view, and click 'apply'. Then, in the drop-down menu in the overhead toolbar, select the variable you want to see (the default is likely to be something like 'vtkBlockColors'). Then, change representation from 'surface' to 'wireframe' or 'surface with edges'. You should then be able to see your mesh. 


** Here's a cartesian mesh, visualised using Paraview and showing the software interface. 
<img src="https://github.com/kuangdai/AxiSEM-3D/wiki/images/mesh_cartesian.png" width=600>


A few things that are worth checking: 

* You have fluid regions where you expect to have them 
* That the minimum resolved period is about what you want it to be, and the timestep is reasonable (this can be hard to judge). 
* You can also check the size of the mesh by overlaying a solid of known size: go to 'Sources' in the uppermost option bar, and select 'disk' or 'box' where you can add an overlay to check sizing. 
* Be aware of ridiculously large aspect rations or skewnesses in your elements. AxiSEM3D can handle things pretty well, but if your elements are very deformed, you may run into stability issues. Very deformed would be an aspect ratio >> 1, for example. 

In addition to the errors we've already discussed, one common issue when dealing with strong velocity contrasts is for the mesh refinement to fail. You will get a warning from the mesher here, and you can fix it by changing the `--refinement' flags (you might need to play around to get it to work). 

You should bear in mind that just because a mesh is produced, it doesn't mean it will work (or be sensical). For example, if you get your columns in the wrong order in your .bm file, the mesher will happily produce a model with v_s > v_p, but this makes no physical sense and the code will be unstable. Of course, no one's ever done this before, or spent many months trying to find the error... 

## 7. Using your mesh 

Once you've made your mesh and checked it, the next thing to do is to make sure that it's linked properly to the input files for AxiSEM3D. These are described later on, but just make sure you're consistent: file names need to match, if you have attenuation in your mesh, make sure it's also on in the solver input files, and so on. 
