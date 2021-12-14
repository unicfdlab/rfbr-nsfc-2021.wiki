The computational domain (see Fig.) includes **inlet** region, **outlet** region and rigid **walls**. The problem is described in [https://turbmodels.larc.nasa.gov/backstep_val.html](https://turbmodels.larc.nasa.gov/backstep_val.html) .

Results can be discussed at [cfd-online.com discussion thread](https://www.cfd-online.com/Forums/openfoam-verification-validation/240069-pimplefoam-validation-square-jet-seabed-scour-numerical-model.html).

![backward facing step computational domain](https://github.com/unicfdlab/rfbr-nsfc-2021/blob/main/validation-backwardStep-2D/Figures/backwardBC.png)

During validation several parameters were varied to study their influence on the resulting distribution of wall shear stress:
- turbulence model (k-w SST, k-e)
- inlet conditions (k, omega, epsilon)
- grid resolution (y+)

[OpenFOAM files are located in the repository](https://github.com/unicfdlab/rfbr-nsfc-2021/tree/main/validation-backwardStep-2D)

Results of k-epsilon model validation are presented on fig. Vertical axis -- wall shear stress divided by density, horizontal axis -- non-dimensional distance from the step.

![](https://github.com/unicfdlab/rfbr-nsfc-2021/blob/main/validation-backwardStep-2D/Figures/ke.png)

Results of k-omega model validation are presented on the next fig. Vertical axis -- wall shear stress divided by density, horizontal axis -- non-dimensional distance from the step.

![](https://github.com/unicfdlab/rfbr-nsfc-2021/blob/main/validation-backwardStep-2D/Figures/kw.png)

Comparison of different velocity profiles is present on the next fig. Vertical axis -- horizontal velocity, horizontal axis -- vertical distance from wall.

![](https://github.com/unicfdlab/rfbr-nsfc-2021/blob/main/validation-backwardStep-2D/Figures/Uprofile.png)