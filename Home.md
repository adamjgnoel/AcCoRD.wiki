# Introduction

Welcome to the wiki of the AcCoRD Simulator (Actor-based Communication via Reaction-Diffusion). AcCoRD is a simulation tool for molecular communication. It is a hybrid microscopic/mesoscopic simulator that functions as a generic solver of stochastic reaction-diffusion but which has been developed from the perspective of communications analysis. The focus is to efficiently generate the statistics of molecule observations at some location (i.e., at a receiver).

This wiki was adapted from the README for v0.4.1 (2016-02-18), with more details about the status of development and how to use the simulator.

## Audience

If you are a communications researcher who is interested in studying molecular communication, then you are the intended audience, but anyone interested in the multi-scale simulation of reaction-diffusion systems should also find AcCoRD useful.

## Development Status

Development of AcCoRD is on-going. The executables (for Windows, Debian/Ubuntu, and RHEL/CentOS) are available here: https://github.com/adamjgnoel/AcCoRD/releases

Existing bugs and planned features are described on the Issues page: https://github.com/adamjgnoel/AcCoRD/issues

Most identified "bugs" are either:  
1) Parameters ignored in configuration files because they haven't been implemented yet  
2) Cases where the simulator does not recognize errors in the configuration file.

# Background

AcCoRD development began in October 2014 with the motivation to develop a reaction-diffusion simulation tool that would be suitable for the communications research community. The goal was to integrate recent advances in stochastic reaction-diffusion models. The overall design of AcCoRD is very much inspired by Smoldyn (http://www.smoldyn.org/), which is also a microscopic reaction-diffusion solver (and which, coincidentally, has also recently added mesoscopic regions). The key differences with Smoldyn relate to AcCoRD's communication focus. AcCoRD's intended use is to capture the dynamics of a communications system, i.e., with a transmitter and receiver. Transmitters are implemented as "active actors", which manually add molecules to the environment. Observations by receivers are recorded as "passive actors". The placement of actors is defined by the user, and the only information that AcCoRD saves is that related to actor behavior. Furthermore, simulations are designed to be run repeatedly (i.e., an arbitrary number of times, but could easily be tens to hundreds of thousands of times), so that accurate receiver statistics can be generated.

AcCoRD is developed in C in order to have precise control over memory management and access to very fast algorithms for random number generation, linked list operations, and related computational tasks. Some utilities have been written (and will be written) in MATLAB to facilitate post-processing.

While a formal publication on the design of AcCoRD is in preparation, the general motivation and some of the implementation ideas were presented in the following conference papers:  
- A. Noel, K.C. Cheung, and R. Schober, On the Statistics of Reaction-Diffusion Simulations for Molecular Communication, in Proc. ACM NANOCOM 2015, Sep. 2015. DOI: http://dx.doi.org/10.1145/2800795.2800821 - the simulations in this paper were completed with proof-of-concept MATLAB code  
- A. Noel, K.C. Cheung, and R. Schober, Multi-Scale Stochastic Simulation for Diffusive Molecular Communication, in Proc. IEEE ICC 2015, pp. 2712--2718, Jun. 2015. DOI: http://dx.doi.org/10.1109/ICC.2015.7248471 - the simulations in this paper were completed with AcCoRD v0.1, which was an early 2D build

# Summary of Implemented Features

AcCoRD currently has the following features:
* 3D multi-scale hybrid reaction-diffusion
* Environment described as union of cubes and spheres. Cubes can be microscopic (track individual molecules) or mesoscopic (assume uniform molecule density throughout the cube). Spheres must be microscopic but can be infinite in size (i.e., unbounded environment).
* Chemical reactions of 0th, 1st, and 2nd order in mesoscopic regime. No 2nd order reactions permitted in microscopic regime (for now).
* Readable configuration and simulation output files. Configuration is described using the JSON interchange format
* Flexible placement of molecule sources and observers
* Molecule sources based on "Concentration Shift Keying" (CSK) modulation of independent symbols, with user-defined pulse widths and switches for stochastic or deterministic molecule release
* Molecule observers record number of specified types of molecules (and optionally their positions) over a subset of the simulation environment.
* Even in the microscopic regime, molecule creation and chemical reactions can occur on a time scale smaller than the microscopic time step.

A complete version history can be found in CHANGELOG.txt

# Installation

There are two installation options:  
1) (BASIC) Use a pre-compiled binary from the releases page: https://github.com/adamjgnoel/AcCoRD/releases
Debug and optimized versions exist for Windows,
Debian/Ubuntu Linux, and RHEL/CentOS Linux. No further action is required before running the simulator, unless file permissions need to be modified (e.g., in Linux, type "chmod +x FILENAME" in a terminal to enable execution of FILENAME). It is recommended to use a "config" folder to store configuration files and a "results" folder to store simulation output. AcCoRD will detect these folders automatically if they are in the working directory or are subdirectories of the working directory's parent.

Windows binaries were compiled using GCC 4.8.1 on minGW and the C99 standard of C.
Debian/Ubuntu binaries were compiled using GCC 4.8.4 and the C99 standard of C.
RHEL/CentOS binaries were compiled using GCC 4.8.3 and the C99 standard of C.

2) (ADVANCED) Build from source code. This is needed if you want to use different compilation
parameters. The src directory contains scripts for Windows, Debian/Ubuntu, and RHEL/CentOS builds (note that the linux build scripts are identical except for the binary filenames in order to distinguish between them). Run a script from
the command line while in the "src" directory and the binary will be placed in the "bin" directory. GCC and standard C libraries are required.
* build_accord_opt_win.bat builds the optimized Windows version with executable accord_win.exe
* build_accord_debug_win.bat builds the debug Windows version with executable accord_win_debug.exe
* build_accord_opt_dub builds the optimized Debian/Ubuntu version with executable accord_dub.out
* build_accord_debug_dub builds the debug Debian/Ubuntu version with executable accord_dub_debug.out
* build_accord_opt_rc builds the optimized RHEL/CentOS version with executable accord_rc.out
* build_accord_debug_rc builds the debug RHEL/CentOS version with executable accord_rc_debug.out

If using Windows, minGW is recommended for GCC http://www.mingw.org/

You may need to change the file permissions to execute the build script in Linux (e.g., chmod +x FILENAME).

Example calls for compiling the optimized version:  
From Windows command line: build_accord_opt_win.bat  
From shell in Debian/Ubuntu: ./build_accord_opt_dub


# Basic Usage

AcCoRD is run from the command line. It takes 2 additional (optional) arguments when called:  
1) Configuration filename. Config file must be defined relative to one of 3 locations. AcCoRD will first search the current directory, then the "config" subdirectory, and finally the "../config/" directory. There are a number of sample configuration files provided to demonstrate AcCoRD functionality.  
2) Seed value for random number generator (will override value specified in config file). You can read more about the meaning of the seed value in HOWTO_DEFINE_CONFIG.txt

If there are no additional arguments, then a default config file is used ("accord_config_sample.txt").  
If there is one additional argument, then it must be the configuration filename.

Sample call from Windows command prompt (where both the executable and the configuration file are in the current directory):  
accord_win.exe myconfig.txt 2  
Sample call from Linux shell while in the AcCoRD "bin" directory while the configuration file is in "../config/":  
./accord myconfig.txt 2

To import simulation output as a structure in Maltab, use the accord_import function found in the matlab folder of the source code. Please note that the files in the "JSONLab" subdirectory are required for this function. The call is:  
[data, config] = accord_import(FILENAME, SEEDRANGE)

where FILENAME is the output filename to load (including the relative path, if applicable, but excluding the '_SEEDX.txt' suffix), SEEDRANGE is a vector specifying the seed values to import (each seed value corresponds to one pair of output files), and "data" and "config" are output structures. accord_import will search for the output file in its current directory, then in the "config", "../config/", "../", "../../", and "../../config" directories (and in that order).

The accord_import function will also save the "data" and "config" structures to a MATLAB mat-file named CONFIG_NAME_out.mat in the "matlab" directory, where CONFIG_NAME is the name of the configuration file that was originally used to run the simulation.

The "config" structure will contain all of the parameters specified in the original configuration file, using a format similar to that in the configuration file.  
The "data" structure will contain the data from both the output and output summary files. The names of the structure members are similar to those used in the output files themselves, so reading the structure should be straightforward.  
Examples:  
* data.numRepeat -> total number of independent realizations (aggregated from all seed values).
* data.activeID(i) -> index (in the global actor list) of the ith actor in the active actor list. The global list includes both active and passive actors in no particular order.
* data.activeBits{i}(j,k) -> value of the kth bit sent by the ith active actor (indexed from the active actor list) in the jth simulation realization.
* data.passiveRecordMolID{i}(j) -> index (in the global molecule list) of the the jth molecule being observed by the ith recorded passive actor.
* data.passiveRecordCount{i}(j,k,l) -> number of molecules of the kth type observed by the ith recorded passive actor in the lth observation of the jth simulation realization.




# Licensing

Main AcCoRD files are copyright 2016 by Adam Noel under the "BSD Simplified" license. For full details of licensing, including use of third-party code, please see LICENSE.txt


# Credits

Developed and maintained by Adam Noel (www.adamnoel.ca)

Testers: M. Halimeh and T. Schwering

Supervision and Support: Profs. K. C. Cheung, A. Hafid, D. Makrakis, and R. Schober.
