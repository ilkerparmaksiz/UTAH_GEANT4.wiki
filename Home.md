# Prerequisites

[ROOT](https://root.cern/install/)<br>
[GEANT4_10.06.p03](https://geant4.web.cern.ch/support/download_archive)
# Installation
```
cd Build 
cmake ..
make -j4
if everything is successful
cd ..
```
# Run
## Graphical Mode (for making sure geometry looks good)
`./Build/app/G4_QPIX -i macros/Am241_init.mac`

## Batch Mode (for running events)
`./Build/app/G4_QPIX -n 1 macros/Am241_init.mac`

## For more 
`./Build/app/G4_QPIX --help`

# About Macros
## Config  
This macro contains all the variables related to detector dimensions and other important variables for simulation. 

```
Example
macros/Am241_config.mac 
```

## Init
This macro registers all the actions that your detector needs to run and config file(above) is needed to be included in order your changes to be simulated.
```
Example 
macros/Am241_init.mac
```