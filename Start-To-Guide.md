Note: Currently this guide is for Windows OS

## Install Texas Instruments CCS

TI CSS can be downloaded [here](http://www.ti.com/tool/ccstudio). 

For OOS-7, the Free (16 KB code limit for MSP430) can be used.

## Clone the OOS-7 repository

`git clone https://github.com/CoSys-Lab/dash7-ap-open-source-stack.git`

## Import the d7aoss library in CCS
* create new CCS project
* use project name "d7aoss" and output type "static library"
* do not use the default location but point it to /d7aoss in the repository
* select CC430F5137 as device, or the one suited for your hardware
* select the empty project template and click finish
* when using a cc430, choose the correct platform in hal/cc430/platforms/platform.h
* in the phy directory include only the used radio in the build, exclude all others (e.g. stub)
  (right click the folder - Biuld - Exclude resource from build)
* in the hal directory include only the used hardware in the build, exclude all others (e.g. stub)
* build the project

## Test Example Application
For this example the star network example will be used.

### Endpoint node

* Create a new CCS Project
** Name: star_push_endpoint_example
** As location, use examples\star_push_endpoint_example of the repository
** Select the correct device
** Select "Empty Project"
