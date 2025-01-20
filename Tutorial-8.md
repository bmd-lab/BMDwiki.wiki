# VASP

This tutorial provides an introduction to the basics of VASP and its usage. We will guide you through running your first VASP calculation, using an FCC silicon crystal as an example.


Before running calculations with VASP, several essential files must be present in your working directory. These files serve distinct purposes, and all are required for VASP to function properly. The four key files are:

```
INCAR POTCAR KPOINTS POTCAR 
```

## INCAR

The INCAR file is the primary input file for VASP, controlling the tasks to be performed and their execution methods. The file includes various tags that specify algorithms and define the parameters VASP will apply during calculations. If certain parameters are not explicitly set, VASP automatically uses default values that can be found on the [vasp wiki page](https://www.vasp.at/wiki/index.php/INCAR).

For the Silicon crystal structure, we will use this INCAR:

```
System = fcc Si
ISTART = 0
ICHARG = 2
EDIFF = 1e−4
EDIFFG = 1e-3 #EDIFF×10
ENCUT = 240
ISMEAR = 0
SIGMA = 0.1
NPAR = 4
NSW = 0
```
there are 300 flags to work with and you can find them in vasp wiki

##
Congratulations, you have learned how to run VASP. Now you can learn how to use USPEX in [Tutorial 9](https://github.com/bmd-lab/tutorials/wiki/Tutorial-9)