Note: Currently this guide is for Windows OS

## Install Texas Instruments CCS

TI CSS can be downloaded [here](http://www.ti.com/tool/ccstudio). 

For OSS-7, the Free (16 KB code limit for MSP430) can be used.

## Clone the OSS-7 repository

`git clone https://github.com/CoSys-Lab/dash7-ap-open-source-stack.git`

## Import the d7aoss library in CCS
* create new CCS project
 * use project name "d7aoss" and output type "static library"
 * do not use the default location but point it to /d7aoss in the repository
 * select CC430F5137 as device, or the one suited for your hardware
 * select the empty project template and click finish
* when using a cc430, choose the correct platform in hal/cc430/platforms/platform.h
* in the phy directory include only the used radio in the build, exclude all others (e.g. stub)
  (right click the folder - Build - Exclude resource from build)
* in the hal directory include only the used hardware in the build, exclude all others (e.g. stub)
* build the project

## Test Example Application
For this example the star network example will be used.

### Endpoint node

* Create a new CCS Project
 * Name: star_push_endpoint_example
 * Output Type: Executable
 * As location, use examples\star_push_endpoint_example of the repository
 * Select the correct device
 * Select "Empty Project"
* Configure application to use d7aoss
 * go to project properties (right click on project - properties)
 * Build - Dependencies - Add - d7aoss
 * Build - MSP430 Compiler - Include Options - Add Icon - Workspace - d7aoss
* Configure linker
 * open lnk_cc430f*.cmd
 * add ` -l "../../../d7aoss/Debug/d7aoss.lib"` at the end of the file the path should point to the d7aoss.lib file created by the d7aoss project

### Gateway node

Do exactly the same for the examples\star_push_gateway_example, name this project star_push_gateway_example

## Program the nodes

Program the endpoint to one or more nodes, program the gateway to an other one.
Currently we use the [Olimex MSP430-JTAG-TINY-V2](https://www.olimex.com/Products/MSP430/JTAG/MSP430-JTAG-TINY-V2/).

## RSS Logger
* You can use the d7-logger in tools\pylogger_rss to log the data of the star_push_gateway_example.

## Debug / Log

* You can use the d7-oss-logger in tools\PyLogger to log debug or application data. 
* You can use the file d7aoss\framework\log.h to define the loglevel of the framework.
* With the star_push_gateway_example you will not see any information if you do not enable any logging in log.h, since the application itself does not use the methods in log.h
* Tracing can be enabled by project properties - Build - MSP430-Compiler - Advanced Options - Entry/Exit Hook Options - select name in both entry_param and exit_param.

If you use the logger on the gateway of the example and have one endnode programmed you should have an output similar to:
![Logger](images/logger.png)

[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/725ca2b507c1d85404803b081f882cab "githalytics.com")](http://githalytics.com/CoSys-Lab/dash7-ap-open-source-stack)