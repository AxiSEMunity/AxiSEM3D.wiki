1. [ Introduction ](#intro)
2. [ Low resolution testing ](#test)
3. [ Running a full resolution run ](#full)
4. [ Optimising Nr manually ](#guess)
5. [ Wavefield learning ](#learn)
6. [ Debugging complexity maps ](#bug)

<a name="intro"></a>
## 1. Introduction
The Nr field is the heart piece of the AxiSEM3D method. It sets it apart from standard 3D methods, giving it versatility and the potential to save significant computational cost. Moreover, the complexity maps obtained from [wavefield learning](#learn) can be used to analyse and describe the wavefield. The Nr field functionality may seem daunting at first, but it increases the control the user has over the cost-accuracy trade-off and it simplifies the progression from cheap test simulations to full simulations.

As explained in the meshing section, AxiSEM3D uses a 2D mesh despite being a fully 3D method. Sampling in the 3rd dimension is determined by the Nr field. Specifically, Nr is the number of evenly spaced sampling points in the azimuthal direction of the cylindrical coordinate system. The number can be different for each point on the 2D mesh (i.e. Nr(s,z)). To retain roughly constant sampling intervals, Nr should increase linearly with distance from the axis.

<a name="test"></a>
## 2. Low resolution testing
One of the advantages of the AxiSEM3D configuration is that the simulation can performed in a 2D slice of the model without changing the set-up at all. All that needs to be done for this is to set the following options in *inparam.nr.yaml*:
* *type_Nr: CONSTANT*
* *constant: 1*

This is very useful in practice, when setting up a new simulation. All the initial testing and debugging can be done at a fraction of the cost.

<a name="full"></a>
## 3. Running a full resolution run
The whole point of the AxiSEM3D set-up is that the required resolution along the azimuth is significantly lower than the resolution of the 2D mesh. Nevertheless, users may desire to familiarise themselves with the method by running a few tests where the resolution around the azimuth is equal to the mesh resolution. To do so, one should calculate the Nr required to resolve the outer edge of the modeling domain fully:

    Nr_max = round(2 * pi * x_max / (dx / 4))
    
Here, dx is the minimum mesh spacing. It is divided by 4 to account for the fact that mesh elements are further subdivided to create a spectral element mesh.

Now, the inputs are set to:
* *type_Nr: CONSTANT*
* *constant: any value equal to or larger than your calculated Nr_max*
* *bound_Nr_by_inplane: true*

The *bound_Nr_by_inplane* option ensures that sampling intervals are not smaller than dx / 4, and this leads to the desired linear increase of Nr with distance from the axis. Generally speaking, this option should always be set to true.

<a name="guess"></a>
## 4. Optimising Nr manually
To rigorously optimise the Nr field of a simulation, [wavefield learning](#learn) has to be performed during a full resolution run. But, in practice, users develop a feeling for the sort of Nr values to expect with the types of models they simulate. They are then able to save computational cost from the get go by capping Nr to an expected maximum value. Unfortunately, at this stage, this is really just a matter of experience and we cannot provide any reliable rules of thumb. But we can supply some practical tips from our own experience:

* **Basic:** the standard approach is to use a Nr bound by inplane resolution and a constant cap, i.e.:
    * *type_Nr: CONSTANT*
    * *constant: an educated guess for the maximum possible Nr-value*
    * *bound_Nr_by_inplane: true*
* **Advanced:** for global models, depth-dependent variations of Nr can be predicted rather well (shown in Leng et al. 2019), so it may be better to use the analytical field rather than a constant cap Nr, i.e.:
    * *type_Nr: ANALYTICAL*
    * *control_depths: vector of depths where max Nr is known (unit in metres, vector given as [depth1, depth2, ...])*
    * *Nr_at_control_depths: educated guess for the maximum possible Nr-value at the above depths (also given as vector)*
    * *bound_Nr_by_inplane: true*
* Note: the analytical section is specifically written to allow for easy additional user input in case they observe other predictable variations
* **Ballpark:** Hard to say as this depends on model smoothness, size, the source frequency and many other factors. But to give some numbers, below 500 is considered a rather small run and above 1500 is considered rather big.
* **Always double check:** It comes at little extra cost to switch on wavefield learning when performing a simulation. This allows you to double check your initial guess for the Nr field and, if everything worked well, you may even use the resulting map to fully optimise your run in the future. Details on what to look our for when checking your initial Nr field are given [here](#check).
* **Changing source frequency:** We have fared well with the assumption that doubling the source frequency also doubles the maximum Nr

<a name="learn"></a>
## 5. Wavefield learning

Wavefield learning is the method which determines the minimum azimuthal resolution, Nr(s,z), required to resolve all the features of the wavefield. For this, a test simulation at a higher azimuthal resolution (either [full resolution](#full), [manually optimised resolution](#guess), or the [modified result from another learned run](#reuse)) must be used as a starting Nr field. To perform wavefield learning, the following option must be set in *inparam.nr.yaml*:
* *enable_scanning: true*

The run will produce an additional output file, but otherwise it is no different than a non-learning run. The overhead from learning is small, but can be further decreased by increasing *num_steps_per_mesh_period* and setting *vertex_only: true*.

#### The Wavefield Learning Parameters

The other options in the wavefield scanning section of *inparam.nr.yaml* allow the user to define what exactly constitutes a "fully resolved wavefield". The needs for accuracy can differ between applications and some allowance must be made for numerical errors. The option *threshold_Fourier_convergence* allows direct user control over the cost-accuracy continuum. More options are available to customise the scanning algorithm based on physical properties of the wavefield. Notably, we have

* *relative_amplitude_skipped* - this enables the user to limit learning to the larger events using a fraction of the biggest recorded amplitude in each respective point as a threshold 
* *max_num_peaks* - this option has two practical applications:
   1. it can be used in conjuntion with *relative_amplitude_skipped* to limit the memory usage of the learning algoritm
   2. it can be used as an alternative to *relative_amplitude_skipped*, limiting learning to the largest N events arriving in each respective point. This is more robust with respect to numerical errors than the *relative_amplitude_skipped* method. To use the option in this manner, set *relative_amplitude_skipped: 0.*
* *absolute_amplitude_skipped* - this option allows the user to cut out events which are suspected to be numerical noise. This becomes crucial if *threshold_Fourier_convergence* is made very small.

Here are practical examples:

1. A global-scale simulation aiming to resolve first arrivals and surface waves
    * this method is used in Leng et al. 2019
    * there are two equivalent ways of setting this up:
        1. *relative_amplitude_skipped: 1.*
        2. *max_num_peaks: 1*
    * this is the most robust wavefield learning method and makes *absolute_amplitude_skipped* superfluous
2. A local-scale simulation in a complex medium with multiple reflections
    * this method is used in Haindl et al. (in review)
    * using the following options:
        1. *relative_amplitude_skipped: 0.*
        2. *max_num_peaks: 10*
    * as long as *max_num_peaks* is not set too high, *absolute_amplitude_skipped* is superfluous

#### The Output

The output file is a NetDCF File where the starting Nr (*starting_Nr_for_scanning*), the learned Nr (*pointwise_Nr*) and the (s,z) coordinates (*pointwise_sz*) of every learned point are given as vectors. If the *vertex_only* option is set, the length of the vectors will be equal to the number of points in the 2D input mesh. Else, the length of the vectors will be almost 16 times larger.

It is important to double check this file<a name="check"></a>. If there are any points where the learned Nr is equal to the starting Nr (i.e. it is maxed out), there may be a problem. Plot a map of the learned Nr(s,z) (such a plot is referred to as a **complexity map**). If Nr is maxed out anywhere but in the close vicinity of the axis, chances are:
1. The learning parameters were not robust enough, and the algorithm attempted to fit numerical noise.
2. The starting Nr was not high enough.
3. There is an instability. Instabilities often show up on complexity maps before they become visible on synthetics.

A good indicator of which issue is at play is the region affected by the *bound_Nr_by_inplane* option (this region can easily be identified by plotting the starting Nr: inplane binding is in effect where the starting Nr increases linearly with the distance from the axis). The sampling here is set to the physical upper limit of the wavefield complexity and, hence, Nr should never be maxed out. If it is, the problem is likely based on noise fitting or an instability. Otherwise, the starting Nr was set too low and the result of wavefield learning and any synthetics will be off as a result.

#### Using the Wavefield Learning Result

To use your wavefield learning result for future runs, move the NetCDF file to the input folder, and set the following options in *inparam.nr.yaml*:

* *type_Nr: POINTWISE*
* *pointwise:*
    * *nc_data_file: your file name*
    * *multip_factor: 1.*

If you want to re-use a complexity map from a different but similar simulation, these are a few things to consider:<a name="reuse"></a>
* don't worry about different mesh spacings - AxiSEM3D interpolates Nr maps automatically
* complexity is roughly proportional to source frequency, so if you double the source frequency, set *multip_factor: 2.* or higher
* it may be worth increasing *multip_factor* and/or manually adding a constant value to the learned Nr as an error margin, to account for differences between the models
* if the new model is equal to the old one with an additional localised structure, it is completely valid to manually increase Nr in the vicinity of the new structure, creating a modified map
* as always, double whether check the re-used map is indeed appropriate by setting *enable_scanning* to true

<a name="bug"></a>
## 6. Debugging complexity maps

So far, we have come across two common issues that may arise when doing wavefield learning and we have assembled a (hopefully exhaustive) list of potential causes. 

#### Problem 1: Nr is 1 in parts of or the entire complexity map
This may be caused, either by a mistake in the 3D model input, or by a source with such low amplitude, that the arrivals do not pass the threshold of numerical error. If you experience this issue, try the following:

1. Check if the 3D models are loaded properly (for a homogeneous model Nr = 1 would be correct).
2. Check if the wavefield reaches all parts of the modeled domain within the simulated time
3. Try to decrease *absolute_amplitude_skipped* or increase the source amplitude

#### Problem 2: Nr is maxed out in seemingly random parts of the map and the rest looks fine
More often than not, raising the starting Nr cap fixes the problem. To make a better diagnosis, guidelines are given [here](#check). These should be your next steps:

1. Raise the Nr cap (but do not disable *bound_Nr_by_inplane*)
2. If the problem persists, experiment with increasing *relative_amplitude_skipped* and *absolute_amplitude_skipped*, and potentially lowering *threshold_Fourier_convergence*
3. Setting *max_num_peaks: 1* results in an Nr map which does not account for multiple reflections, but it is the most robust method with respect to noise and hence good for debugging
