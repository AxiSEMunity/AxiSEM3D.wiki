# Types of output 

Axisem3D can be configured to output seismic wavefields in two main ways: by stations or by elements. The stations options is perhaps the more traditional approach, in which a list of seismic station coordinates is provided, and various seismic wavefields are dumped at those stations. The elements option enables more general output geometries, such as dumping various seismic wavefields on slices through the planet. Outputting wavefields in this way allows for downstream applications such as wavefield animations or kernel computations.

In this wiki section we will go through both options in detail, and in particular explain the various parameters that affect the station and element outputs.

## Station output

A standard reason to run a forward model is to obtain seismograms at given locations on the planet, e.g. corresponding to the locations of real seismic stations. In AxiSEM3D you can pass a list of so called station groups that will define the desired locations and outputs. A station group can for instance be the global seismic network containing all the corresponding stations, or the US array, or even a collection of stations bearing no connection to reality. 

Let us look at a real input file that you can find in [this example](https://github.com/kuangdai/AxiSEM-3D/tree/master/examples/01_spherical_Earth_PREM_50s/input/inparam.output.yaml) of a 50s run in PREM, and go through each option. 

You can see that in this example, `list_of_stations_group` contains two entries indexed by dashes: 

`- global_seismic_network_GSN` and `- USArray_transportable`. Each of those entries have the same parameters that need setting, and we will now go through them in detail. 

### `locations`

- `station_file`

For this we need to specify a `station_file`, which is a text file where each row is a station, and the columns are "name", "network", "x1", "x2", "useless", "x3". "useless" is only present for reasons of compatibility with specfem, and the values in that column are discarded. "x1", "x2", and "x3" can take on different values, viz. "latitude", "distance", or "x" for x1, "longitude" or "azimuth" for x2, and "radius" or "depth" for x3. The meaning of each of these options is detailed in the next two points.
- `horizontal_x1_x2`:
Choose from "LATITUDE_LONGITUDE", "DISTANCE_AZIMUTH", or "XY_CARTESIAN". "LATITUDE_LONGITUDE" are the standard way of specifying stations in a geocentric system, with units of radians. "DISTANCE_AZIMUTH" is a way to specify stations in a source-centered coordinate system, where "distance" is in meters for cartesian meshes and radians for spherical meshes, and azimuth is in radians. "XY_CARTESIAN" is specifically for cartesian meshes, and is in meters.

- `vertical_x3`:
Choose from "RADIUS" or "DEPTH". "RADIUS" counts from the center of the Earth, and "Depth" from the surface. For both the unit is meters.

- `ellipticity`:
If `horizontal_x1_x2` is set to "LATITUDE_LONGITUDE", setting `ellipticity` to "true" will correct for ellipticity when locating the stations.

- `depth_below_solid_surface`:
If the vertical coordinate of stations is set to "DEPTH", choosing "true" for `depth_below_solid_surface` will use the solid surface as the origin.

- `undulated_geometry`:
If set to "true", the vertical coordinate of stations (either "DEPTH" or "RADIUS") will be determined with respect to the undulated geometry, otherwise with respect to the reference geometry. 

### `wavefields`

We have now set all the parameters that determine the location of the stations, and we can proceed to set the parameters that will specify which seismic quantities we want to output.

- `coordinate_frame`: Choose from "spz", "RTZ", "ENZ", "xyz". "spz" or (s, phi, z) is the natural reference frame of AxiSEM3D, "RTZ" is (radial, transpose, vertical), "ENZ" is (east, north, vertical), and "xyz" is (x,y,z) in a source-centered frame.

- `medium`: Choose from "SOLID" or "FLUID". `medium` determines whether the stations are contained in a solid or a fluid medium. Note that within a given station group, all stations must belong to the same medium.

- channels:
  
  - Channels available when `medium` set to "SOLID":
    - displacement: U, U1, U2, U3, U_NORM (or |U|)
    - gradient of displacement: G, G11, G12, G13, G21, G22, G23, G31, G32, G33, Gii (or G_I1)
    - strain: E, E11, E12, E13, E21, E22, E23, E31, E32, E33, Eii (or E_I1), E_J2
    - stress: S, S11, S12, S13, S21, S22, S23, S31, S32, S33, Sii (or S_I1), S_J2
    - curl:  R, R1, R2, R3, R_NORM (or |R|)

  - Channels available when `medium` set to "FLUID":
    - displacement: U, U1, U2, U3, U_NORM (or |U|)
    - scalar potential of displacement (U = ∇X): X
    - pressure: P
  - Note that the "1", "2", "3" in the quantities above are determined by the coordinate frame.
  - using U means [U1, U2, U3], and similarly for G, E, S and R; duplicated channels are automatically removed.

### `temporal`

After having determined where and what we want to output, we need to specify how much of it we want.

- `sampling_period`: Choose from "DT", "DTx2", "DTx3", etc. "DT" stands for the time step in the simulation, hence choosing "DT" will perform no temporal downsampling, "DTx2" will output every other time step, etc. 

- `time_window`: Choose "FULL" to record the whole simulation, or specify a time window [t0,t1].

Finally, all that's left to do is to choose your preferred file options.

### `file_options`

-`format`: Choose from "ASCII_STATION", "ASCII_CHANNEL", "NETCDF". The first two options outputs the seismograms as a text file. The difference is that "ASCII_STATION" will create individual text files containing all the channels for each station, and is thus limited to a small number of stations; whereas "ASCII_CHANNEL" produces one file per channel, containing all the stations. Finally, "NETCDF" produces a single netcdf file containing everything, and is much more efficient. There is also a parallel version of netcdf which can be activated in CMakeLists.txt.

-`buffer_size`: During the simulation, the solver buffers time steps in RAM, and only writes to file once in a while, because I/O is costly. The drawback is that a larger buffer size increases memory cost, so bear that in mind if you have a lot of stations.

-`flush`: If set to "true", flushes the file after a buffer is written to it. Doing so minimizes data loss in case of abnormal termination of the simulation, but the drawback is that the performance is affected if you chose a small buffer size.

## Element output 

Rather than obtaining seismograms for specific stations, you may want to save seismic wavefields on more general portions of the mesh. AxiSEM3D allows you to do this with the element output, through which you can save wavefields on given elements through the mesh, specified by ranges. Similarly to station groups seen earlier, you can pass a list of element groups, e.g. defining azimuthal slices, or cuts at a given depth. 

Let us look at a real input file that you can find in [this example](https://github.com/kuangdai/AxiSEM-3D/blob/master/examples/03_Cartesian_SEG_EAGE_salt_5Hz/input1D/inparam.output.yaml) of a 5s run in a salt model on a cartesian mesh, and go through each option. 

You can see that in this example, `list_of_elements_group` contains two entries indexed by dashes: 

`- orthogonal_azimuthal_slices` and `- Fourier_coefficients_ocean_floor`. Each of those entries have the same parameters that need setting, and we will now go through them in detail. 

### `elements`

You need to specify a horizontal and a vertical range which contains the elements. Note that an element will be considered within the range if its centre is.

-`horizontal_range`: The horizontal range, indexed by theta for a spherical mesh, and by s for a cartesian mesh.
-`vertical_range`: The vertical range, indexed by r for a spherical mesh, and by z for a cartesian mesh.

### `inplane`

These are options relating to inplane properties of the elements, e.g. edges and GLL points.

-`edge_dimension`: Choose from "HORIZONTAL", "VERTICAL", or "BOTH". This specifies whether to record only on one outer edge of the element, or on both (i.e. the whole element).

-`edge_position`: ??

-`GLL_points_one_edge`: Allows you to only select a subset of GLL points to dump, and thus achieve inplane downsampling. For instance if you chose a simulation with a polynomial order npol = 4 for the spectral elements, you can pass [2] to only dump the central GLL point, [0,4] to only dump the vertices, [0,2,4] for the vertices, the edge centres, and the element centre; or pass "FULL" to dump everything.

### `azimuthal`

So far we have only been specifying inplane properties, i.e. ranges and downsampling. Once this is done, you have the choice to dump all the Fourier coefficients for those elements, which allows you to create any azimuth you want; or you can only dump given azimuthal slices that you're interested in. This is accomplished by passing a list of azimuths, or a list of latitudes and longitudes. Note that if both lists are empty, you are de facto dumping all the Fourier coefficients.

-`phi_list`: A list of azimuths (in radians) for which the slices will be recorded.

-`lat_lon_list`: ???.  A list of latitudes and longitudes for the recorded slices. Azimuths computed from this list will be appended to `phi_list`.

### `wavefields`

These parameters are the same as for the "Stations output" section.

### `temporal`

These parameters are the same as for the "Stations output" section.

### `file_options`

These parameters are the same as for the "Stations output" section, with the exception that the only available file format is NetCDF.

 

