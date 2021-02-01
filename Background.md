Seismic wave propagation stands at the center of numerous endeavours in science and engineering, ranging from deep-earth tomography to seismic hazard assessment, nuclear monitoring, resource exploration, dynamic earthquake rupture and tsunami generation, volcano monitoring, earthquake early warning, non-destructive testing and extraterrestrial geophysics. Solving the underlying equations accurately in realistic 3D media at resolutions where observed data exists is a formidable challenge, ranking amongst the most demanding supercomputing problems. 

# **An AxiSEM3D primer (5-min read)**

AxiSEM3D is a versatile solver for wave propagation in elastic, viscoelastic, acoustic, fully anisotropic media in whole planets, spherical sections, or local-scale Cartesian domains. Its characteristic feature is a flexible and automated adaptivity to the complexity of underlying structures and wavefields, such that it can run up to 5 orders of magnitude faster in 1D or axisymmetric structures, and up to 2-3 orders of magnitude faster in smooth 3D structures compared to fully discretised 3D models with conventional methods (such as SEM). We call this Azimuthal Complexity Adaptation (ACA), such that AxiSEM3D is an ACA-SEM. The code simulates singular point sources (e.g. single forces, moment tensors, explosions) inside elastic and fluid media (including the atmosphere), but can also be used for simultaneous multiple sources. It boasts an extensive array of output options, including singular seismograms, surfaces, wavefields in 2D and 3D, each for a range of quantities such as displacement, acceleration, pressure, curl, stress tensor, deformation. 

It has extra fuctionality for a wavefield injection approach [3] to further boost computational efficiency for localised heterogeneities, as well as a framework for computing discrete and continuous adjoint wavefields which underpin the sensitivity kernels (Frechet derivatives) for full-waveform inversion with the same speedup [4]. While this capability to compute kernels is the most crucial computational aspect of full-waveform inversion, an actual iterative gradient scheme or other processing steps are not included here. 

![Wavefield snapshot for a simulation of the Virginia earthquake](https://www.earth.ox.ac.uk/wp-content/uploads/2020/07/scattering-768x538.jpg)
 
## 2. What kinds of models and structures can be modelled?

* Rheology, physical systems

AxiSEM3D solves wave propagation in two primary physical systems: (Visco-)elastic and acoustic media. Elastic media can be modeled with full anisotropy of up to 21 parameters [6], acoustic media can be ocean, fluid core or atmosphere [7]. Multiscale 3D structures are honored by a mix of 1) meshing, 2) intra-element polynomial fit, 3) azimuthal pseudo-spectral expansion. The efficiency of AxiSEM3D increases with source frequency for any given 3D structure, as it exploits any smoothness in the structures and wavefields. Localised, strong heterogeneities can be efficiently captured by the hybrid, wavefield injection approach fully embedded within AxiSEM3D [3]. Instead of a discretised ocean, the ocean-load appproximation can be used for longer periods [7]. Given the complexity-adaptive speedup, AxiSEM3D runs at the speed of the axisymmetric method [AxiSEM](www.axisem.info) for 1D or axisymmetric models. The speedup gradually decreases for more and more complex 3D models, but even for very complex structures (SEG/EAGE salt model, ocean bathymetry) it is still almost an order of magnitude faster than state-of-the-art 3D SEM solvers. 

* Interfaces

Undulating interfaces of sharp medium contrasts (surface topography, bathymetry, internal discontinuities such as Moho) are modeled by a particle-relabeling transformation [2]. Most kinds of undulations can be modelled, but two issues need to be met with care: 1) for small-scale, strong undulations, the resultant effective stiffness tensor requires dense discretisation and a small time-step, leading to possibly significantly longer simulation times. 2) As a result of the azimuthal pseudo-spectral expansion and separate sets of equations, interfaces between solid and fluid (ocean-floor, offshore seismic, core-mantle boundary, Earth's surface) must be laterally contiguous along the azimuth. This prevents, for instance, simulations with a local 3D ocean surrounded by continents. Work is in progress to provide an alternative to this limitation. For current workarounds in various settings, consult [2], [5], [7].

* Dimensionality, domains

The code always solves the 3D equations of motion, resulting in a 3-component displacement vector solution, or its derived output quantities such as curl. The dimensionality of the underlying structure can however vary between 1D (e.g. spherically symmetric), axisymmetric, or 3D (including 3D volumetric model heterogeneities, undulating interfaces, sharp or gradational boundaries). AxiSEM3D's inherent wavefield adaptivity links computational cost to model complexity, e.g. running up to 4-5 orders of magnitude faster for 1D models compared to a conventional SEM which is largely oblivious to model complexity. The domain can either encompass a global free surface (either elastic or acoustic boundary conditions) such as for Earth, Mars, asteroids, or be truncated to a fraction of a physical object, e.g. for simulations at crustal scale, sedimentary basins, Antarctica. 

## 3. Method, code and computational aspects
AxiSEM3D solves the weak form of the elastodynamic momentum equations by means of an explicit time-domain, mixed spectral-element and pseudo-spectral method. Relying on a cylindrical coordinate system, it merely requires a 2D mesh to honor major discontinuities, generated by the external package [SalvusMeshLite](https://gitlab.com/Salvus/SalvusMeshLite). A spectral-element discretisation is applied within this 2D domain. The third dimension along the azimuth is adapted to the complexity of the azimuthal wavefield, determined either by means of trial simulations (larger speedup) or more crudely by mere input parameters (smaller speedup). Sources are located along the cylindrical axis, such that the entire configuration is internally rotated to this configuration. Analytical axial boundary conditions ensure exact treatment of all source terms and wavefields. Undulating discontinuities are handled by a particle transformation [2], which leaves the 2D mesh unaltered by transforming undulations to a strongly anisotropic stiffness tensor. SEM discretisation is usually done at 4th-order accuracy, but can be freely adapted. Explicit time marching is done with 2nd (Newmark) or 4th-order (symplectic) schemes and global time stepping. For truncated domains, a mix of absorbing boundary conditions and sponge boundaries is used [5]. The method is fully convergent and benchmarked ([1]--[7]) against numerous independent reference solutions. 

The mesher is written in Python, and the solver in modern C++ while relying on MPI parallelisation. The solver requires netcdf, fftw, boost and eigen libraries. It interfaces with common seismological I/O formats and libraries such as CMTSOLUTION, SAC, ObsPy, ASDF. The code runs very efficiently on parallel infrastructures and has shown excellent scalability up to 12,000 cores and more. 

## 4. Future extensions (interested?)
Localised bases for azimuthal expansion; local time-stepping; GPU; improved load balancing 

## 5. References to cite for usage, copyright, acknowledgements
[1]	Leng, Nissen-Meyer, van Driel, 2016, Efficient global wave propagation adapted to 3-D structural complexity: a pseudo- spectral/spectral-element approach, Geophysical Journal International, 207, 1700-1721

[2]	Leng, Nissen-Meyer, van Driel, Hosseini, Al-Attar, 2019. AxiSEM3D: broad-band seismic wavefields in 3-D global earth models with undulating discontinuities, Geophysical Journal International, 217, 2125–2146

[3]	Leng, Korenaga, Nissen-Meyer, 2020. Three-dimensional scattering of elastic waves by small-scale heterogeneities in the Earth’s mantle, Geophysical Journal International, 223, 1, 502–525, https://doi.org/10.1093/gji/ggaa331

[4]	Szenicer, Leng, Nissen-Meyer, 2020. A complexity-driven approach towards global waveform tomography, Geophysical Journal International, https://doi.org/10.1093/gji/ggaa349

[5]	Haindl, Leng, Nissen-Meyer, 2021. A 3D Complexity-Adaptive Approach to Explore Sparsity in Visco-Elastic Wave Propagation, in review, Geophysics

[6]	Tesoniero, Leng, Long, Nissen-Meyer. Full wave sensitivity of SK(K)S phases to arbitrary anisotropy in the upper and lower mantle, Geophysical Journal International, 222, 412–435, https://doi.org/10.1093/gji/ggaa171

[7]	Fernando, Leng, Nissen-Meyer, 2020. Oceanic high-frequency global seismic wave propagation with realistic bathymetry, Geophysical Journal International, 222,  1178–1194, https://doi.org/10.1093/gji/ggaa248 

AxiSEM3D is published under the MIT license and open for any non-commercial usage. Copyright by Kuangdai Leng (EMAIL?!), Department of Earth Sciences, University of Oxford

Main code author: Kuangdai Leng

Contributors: Claudia Haindl, [Tarje Nissen-Meyer](https://www.earth.ox.ac.uk/people/tarje-nissen-meyer/), Alexandre Szenicer, Benjamin Fernando, Andrea Tesoniero 

Code author for salvus mesher: Martin van Driel

