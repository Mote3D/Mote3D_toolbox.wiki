This example illustrates how to estimate the effective solid phase thermal conductivity of a resorcinol formaldehyde (rf) aerogel developed at [DLR](http://www.dlr.de) [1] by virtual materials testing.

#### Problem statement:
Considering a model domain ![](http://latex.codecogs.com/gif.latex?%5COmega) without internal heat source, as shown below, the steady-state heat equilibrium reads

![](http://latex.codecogs.com/gif.latex?%5Cbar%7B%5Cmathit%7Bq%7D%7D_%7B%5C%2Ci%2Ci%7D%3D0.)

![model domain](https://user-images.githubusercontent.com/25745639/33833582-5c28d5f8-de80-11e7-9f34-9a5beea5fafc.jpg)

According to Fourier's law, the constitutive equation relating heat flux and temperature gradient is given by

![](http://latex.codecogs.com/gif.latex?%5Cbar%7B%5Cmathit%7Bq%7D%7D_%7B%5C%2C%20i%7D%20%3D%20-%5Cbar%7B%5Clambda%7D_%7B%5C%2C%20ij%7D%20%5Cfrac%7B%5Cpartial%20T%7D%7B%5Cpartial%20x_%7B%5C%2C%20j%7D%7D).

#### Virtual testing:
A generic model domain of the rf aerogel microstructure with 1 mm edge length and 60% porosity was generated using [Mote3D](https://github.com/Mote3D/Mote3D_toolbox) [2] (see below).

![model](https://user-images.githubusercontent.com/25745639/33771846-dba8b3ac-dc32-11e7-88db-41e6b4f3f384.jpg)

The microstructure model was then discretized using voxel elements. Three uncoupled steady-state finite element heat transfer analyses using an imposed temperature gradient of ![](http://latex.codecogs.com/gif.latex?%5Cinline%20%5CDelta%20T%20%3D) 100 K and periodic boundary conditions

![](http://latex.codecogs.com/gif.latex?T%28%7Bx_%7Bi%7D%7D%5E%7B&plus;%7D%29%20%3D%20T%28%7Bx_%7Bi%7D%7D%5E%7B-%7D%29%20&plus;%20%5CDelta%20T)

were performed to estimate the effective thermal conductivity of the microstructure model in each spatial direction, assuming a bulk thermal conductivity of 0.5 Wm<sup>-1</sup>K<sup>-1</sup> for rf resin.

#### Results:
Plots of the resulting heat flux distribution computed during the finite element heat transfer analyses are shown below.

![results](https://user-images.githubusercontent.com/25745639/33772463-01de2668-dc35-11e7-9ab0-01614540a6c2.jpg)

The effective heat fluxes across the boundary ![](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cpartial%20%5COmega) in each of the three spatial directions were determined by volume averaging

![](http://latex.codecogs.com/gif.latex?%5Cbar%7Bq%7D_%7Bi%7D%20%3D%20%5Cfrac%7B1%7D%7BA_%7B%5COmega%7D%7D%20%5Cint_%7B%5Cpartial%20%5COmega%7D%20%7Bq%7D_%7Bi%7D%28%7Bx%7D_%7Bi%7D%29%5C%2C%20%5Ctextrm%7Bd%7D%7BA%7D_%7B%5COmega%7D.)

With the resulting effective heat fluxes and the known temperature gradient, the direction-dependent effective thermal conductivities were found to be

![](http://latex.codecogs.com/gif.latex?%5Cbar%7B%5Clambda%7D_%7B11%7D%20%3D%200.012%5C%2C%20%5Cmathrm%7BWm%5E%7B-1%7DK%5E%7B-1%7D%7D%2C)

![](http://latex.codecogs.com/gif.latex?%5Cbar%7B%5Clambda%7D_%7B22%7D%20%3D%200.0074%5C%2C%20%5Cmathrm%7BWm%5E%7B-1%7DK%5E%7B-1%7D%7D%5C%2C%20%5Cmathrm%7Band%7D)

![](http://latex.codecogs.com/gif.latex?%5Cbar%7B%5Clambda%7D_%7B33%7D%20%3D%200.0045%5C%2C%20%5Cmathrm%7BWm%5E%7B-1%7DK%5E%7B-1%7D%7D.)

The variations in the effective thermal conductivities are attributed to the limited size of the microstructure model. For comparison, the solid phase thermal conductivity of a rf aerogel with approximately 83% porosity reported in literature is 0.007 Wm<sup>-1</sup>K<sup>-1</sup> at room temperature [3].

#### References:
[1] J. Laskowski, B. Milow and L. Ratke, _Novel stiff aerogel-aerogel composites for thermal insulation applications_, 20th International Conference on Composite Materials, 2015.<br>
[2] H. Richter, _Mote3D: an open-source toolbox for modelling periodic random particulate microstructures_, Modelling Simul. Mater. Sci. Eng. 25 (3), 2017.<br>
[3] K. E. Wilkes, R. B. Dinwiddie and R. S. Graves (Eds.), _Thermal Conductivity 23_, Technomic Publishing, 1996.