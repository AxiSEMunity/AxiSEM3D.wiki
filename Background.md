## 1. Introduction

AxiSEM3D is a versatile solver for wave propagation in elastic, viscoelastic, acoustic, anisotropic media in whole planets, spherical sections, or local-scale Cartesian domains. Its characteristic feature is a flexible and automated adaptivity to the complexity of the underlying structures and wavefields, such that it runs up to 5 orders of magnitude faster in 1D or axisymmetric structures, and up to 3 orders of magnitude faster in smooth 3D structures compared to fully discretised 3D models. The code runs for singular point source (single forces and moment tensors) in elastic and acoustic media, and can be used for multiple sources simultaneously as well. It has an extensive array of output options, including singular seismograms, surfaces, wavefields in 2D and 3D, and each for a range of quantities such as displacement, acceleration, curl, stress tensor, deformation. 

Based on a mixed spectral-element and pseudo-spectral method, it is a fully convergent method to solve the weak form of the momentum equations. It therefore requires a mesh to honor discontinuities, and given the mixed nature such meshing is only needed in 2D, whereas the third dimension along the azimuth is adapted to the complexity of the wavefield by means of trial simulations. These trial simulations can also be avoided, in which case speedup is still possible, but lower. The code runs very efficiently on parallel infrastructures and has shown scalability up to 12,000 cores and more. 

It has extra fuctionality for a wavefield injection approach to further boost computational efficiency, as well as a framework for computing discrete and continuous adjoint wavefields underlying the sensitivity kernels (Frechet derivatives) for full-waveform inversion. 
 
## 2. What kind of models can be used?

* RHEOLOGY
* INTERFACES
* DIMENSIONALITY
* SCALES & MULTISCALES

## 3. Code specifics - a quick overview

## 4. Computational aspects

## 5. References to cite for usage, acknowledgements