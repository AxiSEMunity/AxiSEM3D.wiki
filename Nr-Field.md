1. [ Introduction ](#intro)
2. [ Low resolution testing ](#test)
3. [ Running a full resolution run ](#full)
4. [ Optimising Nr manually ](#guess)
5. [ Wavefield learning ](#learn)
6. [ Debugging complexity maps ](#bug)

<a name="intro"></a>
## 1. Introduction
The Nr field is the heart piece of the AxiSEM3D code. This is the part of the method which sets it apart from standard 3D methods. It may seem daunting at first, but it increases the control the user has over the cost-accuracy trade-off and it simplifies the progression from cheap test simulations to full simulations.

As explained in the meshing section, AxiSEM3D uses a 2D mesh despite being a fully 3D method. Sampling in the 3rd dimension is determined by the Nr field. Specifically, Nr is the number of evenly spaced sampling points in the azimuthal direction of the cylindrical coordinate system. The number can be different for each point on the 2D mesh. To retain roughly constant sampling intervals, Nr should increase linearly with distance from the axis.

<a name="test"></a>
## 2. Low resolution testing
One of the great advantages of the AxiSEM3D configuration is that the simulation can be performed in, what almost amounts to 2D, without changing the set-up at all. All that needs to be done for this is to set the following options in *inparam.nr.yaml*:
* *type_Nr: CONSTANT*
* *constant: 1*

This is very useful in practice, when setting up a new simulation. All the initial testing and debugging can be done at a fraction of the cost.

<a name="full"></a>
## 3. Running a full resolution run
The motivation behind the AxiSEM3D set-up is that the required resolution along the azimuth is significantly lower than the resolution of the 2D mesh. Nevertheless, users may familiarise themselves with the method by running a few tests where the resolution around the azimuth is equal to the mesh resolution. To do so, one should calculate the Nr required to resolve the outer edge of the modeling domain fully:

    Nr_max = round(2 * pi * x_max / (dx / 4))
    
Here, dx is the minimum mesh spacing. It is divided by 4 to account for the fact that the elements of the 2D input mesh are further subdivided by the code to create a spectral element mesh.

Now, the inputs are set to:
* *type_Nr: CONSTANT*
* *constant: any value equal to or larger than your calculated Nr_max*
* *bound_Nr_by_inplane: true*

The *bound_Nr_by_inplane* option ensures that sampling intervals are not smaller than dx / 4, and this leads to the desired linear increase of Nr with distance from the axis. Generally speaking, this option should always be set to true.

<a name="guess"></a>
## 4. Optimising Nr manually
To rigorously optimise the Nr field of a simulation, wavefield learning (next section) has to be performed during a full resolution run. But, in practice, users develop a feeling for the sort of Nr values to expect with the types of models they simulate. They are then able to save computational cost from the get go by capping Nr to an expected maximum value. Unfortunately, at this stage, this is really just a matter of experience and we cannot provide any reliable rules of thumb. But we can supply some practical tips from our own experience:

* **Basic:** the standard approach is to use a Nr bound by inplane resolution and a constant cap, i.e.:
    * *type_Nr: CONSTANT*
    * *constant: an educated guess for the maximum possible Nr-value*
    * *bound_Nr_by_inplane: true*
* **Advanced:** for global models depth-dependent variations of Nr can be predicted rather well (shown in Leng et al. 2019), so it may be better to use the analytical field rather than a constant cap Nr, i.e.:
    * *type_Nr: ANALYTICAL*
    * *control_depths: vector of depths where max Nr is known (unit in metres, vector given as [depth1, depth2, ...])*
    * *Nr_at_control_depths: educated guess for the maximum possible Nr-value at the above depths (also given as vector)*
    * *bound_Nr_by_inplane: true*
    * Note: the analytical section is specifically written to allow for easy additional user input in case they observe other predictable variations
* **Always double check:** It comes at little extra cost to switch on wavefield learning when performing a simulation. This allows you to double check your initial guess for the Nr field and, if everything worked well, you may even use the resulting map to fully optimise your run in the future. Here's what to look out for: if at any point, *starting_Nr_for_scanning* is equal to *pointwise_Nr*, you have capped Nr too low and the results (including the wavefield scanning result) won't be accurate.
* **Changing source frequency:** We have fared well with the assumption that doubling the source frequency also doubles the maximum Nr
* **Ballpark of Nr:** for fully 3D local-scale models, we have seen anything between 100 (2 homogeneous layers with undulating interface at 5 Hz) and 3000 (SEG/EAGE salt model at 40 Hz)

<a name="learn"></a>
## 5. Wavefield learning
    under construction


<a name="bug"></a>
## 6. Debugging complexity maps

So far, we have come across two common issues that may arise when doing wavefield learning and we have assembled a (hopefully exhaustive) list of potential causes. 

#### Problem 1: Nr is 1 in parts of or the entire complexity map
This may be caused, either by a mistake in the 3D model input, or by a source with such low amplitude, that the arrivals do not pass the threshold of numerical error. If you experience this issue, try the following:

1. Check if the 3D models are loaded properly (for a homogeneous model this result would be correct).
2. Check if the wavefield reaches all parts of the modeled domain within the simulated time
3. Try to decrease *absolute_amplitude_skipped* or increase the source amplitude

#### Problem 2: Nr is maxed out in seemingly random parts of the map and the rest looks fine
This happens if Nr is capped too low. The result may look very erratic, which may give the (often false) impression that the issue is caused by numerical noise. But more often than not, raising the Nr cap fixes the problem.

1. Raise the Nr cap (but do not disable *bound_Nr_by_inplane*)
2. If the problem persists experiment with increasing *relative_amplitude_skipped* and *absolute_amplitude_skipped*
3. Setting *max_num_peaks: 1* results in an Nr map which does not account for multiple reflections, but it is the most robust method with respect to noise and hence good for debugging
