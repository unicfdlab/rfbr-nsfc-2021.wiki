The case validates coupled model of square jet hydrodynamics and seabed scouring (dynamics of seabed surface).

To get matching between numerical results and physical data in the coupled model, settings of the case (initial and boundary conditions, numerical scheme setting and other parameters) must be adjusted. The adjustment is performed for the problem of backward facing step flow until the coincidence with the specified wall shear stress is not met.

The problem of backward facing flow is formulated as follows:

![Sketch for calibration of numerical case settings](https://github.com/unicfdlab/rfbr-nsfc-2021/blob/main/validation-seabed-scouring-by-square-jet/Figs/jetStat.png)

Here vertical distance **h** is measured from the bottom seabed to the centerline of jet inlet (of the height **b**).

[OpenFOAM case for this problem is located in this repository](https://github.com/unicfdlab/rfbr-nsfc-2021/tree/main/validation-seabed-scouring-by-square-jet/hydrodynamics-calibration).

[Test case with bed deformation on the coarse mesh](https://github.com/unicfdlab/rfbr-nsfc-2021/tree/main/validation-seabed-scouring-by-square-jet/testcase-deformationJet2D)

The model is validated using experimental data from work: Subhasish Dey, Arindam Sarkar. Scour Downstream of an Apron Due to Submerged Horizontal Jets // J. Hydraul. Eng. 2006. V.132. N. 3. P. 246-257. DOI: 10.1061/(ASCE)0733-9429(2006)132:3(246)

[Case with seabead scouring after 60 seconds](https://github.com/unicfdlab/rfbr-nsfc-2021/tree/main/validation-seabed-scouring-by-square-jet/deycase-1)

![Flow field and seabed scouring after 60 seconds of process](https://github.com/unicfdlab/rfbr-nsfc-2021/blob/main/validation-seabed-scouring-by-square-jet/Figs/dey-60s.png)