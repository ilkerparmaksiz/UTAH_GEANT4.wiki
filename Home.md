# Prerequisites

[ROOT](https://root.cern/install/)<br>
[GEANT4(latest version recommended)](https://geant4.web.cern.ch/support/download_archive)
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

## Batch Mode (For simulation large number of events)
`./Build/app/G4_QPIX -n 1 macros/Am241_init.mac`

## For more 
`./Build/app/G4_QPIX --help`

# About Macros
## Config  
This macro contains all the variables related to detector dimensions and other important variables for simulation. 
Note: You have to modify following line  with your path in config file. "/QPIX/Action/RunAction/root_output <Your Path>"  in order to save a root file.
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
Note: It is for sure that simulation will work with following init files Am241_init.mac, and electron_init.macro, yet rest of the macro files needs modification.