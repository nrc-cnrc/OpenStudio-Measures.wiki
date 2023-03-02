# NRC OpenStudio-Measures Repository 
NRC's openstudio-measures repository contains measures, scripts, and other simulation environments used by NRC researchers for various activities. Most of these tools are used for large scale analyses; this wiki describes the steps to installing and using these tools.

- Installation 
- Using the measures
- Setting up the OpenStudio-Server
- Contributing/bug report

# Wiki Contents
1. [Background on OpenStudio](#Background-on-OpenStudio)
2. [Applying these measures]
2. [Set up and configure the OpenStudio Server](https://github.com/nrc-cnrc/OpenStudio-Measures/wiki/Set-up-and-configure-the-OpenStudio-Server)
3. [Running the OpenStudio Server](https://github.com/nrc-cnrc/OpenStudio-Measures/wiki/Deploying-OpenStudio-Server)
4. [Bug report](#Bug-report)
# Background on OpenStudio
OpenStudio is a collection of software and other tools for building energy modelling. It includes:

### OpenStudio Application (GUI)
Most commonly referred to as just "OpenStudio". It is the user interface that provides access for general users to build models. At its core, it runs the EnergyPlus simulation engine. It is currently being developed and maintained by the OpenStudio Coalition (private organization).
### OpenStudio CLI
The command line version of the OpenStudio Application, developed and maintained by NREL.
### OpenStudio SketchUp plugin 
A plugin for SketchUp that allows building geometry and fenestration to be drawn graphically and then later exported as an OpenStudio model (.osm).
### Parametric Analysis Tool (PAT)
A program that is used to generate .json files that are used by the OpenStudio-Server to complete (usually) large number of simulation or simulated according to an algorithm (e.g. sampling different input parameter values)
### OpenStudio Server
A deployable server that facilitates parametric simulation and other algorithmic simulation studies involving OpenStudio simulations. These servers can be deployed on a local machine or to the cloud. 
###OpenStudio SDK
The software develop kit for OpenStudio, facilitates the use of OpenStudio with/by other software.

### OpenStudio-Standards
A ruby gem (library of code) that contains methods, variables that support automated (scripted) construction of OpenStudio models (.osm). This repo is intended to be used with our [branch](https://github.com/NREL/openstudio-standards/tree/nrcan_nrc) of the OpenStudio-Standards repository

# Bug report
**Do not post any security issues on the public repository!** See [SECURITY.md](SECURITY.md)
1. Check the [existing issues](https://github.com/nrc-cnrc/OpenStudio-Measures/issues) and see if it's been identified
2. If it has not been previously identified, [create a new issue](https://github.com/nrc-cnrc/OpenStudio-Measures/issues/new/choose)