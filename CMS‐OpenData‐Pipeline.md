## Overview

## Design

<p align="center"> 
<img src="https://github.com/xondikoi03/xondikoi03/blob/main/Resources/Flowchart.png" alt="flow" height=500>
</p>

- The pipeline consists of a AOD for Run 1 and miniAOD for Run 2 as an input file. 
- An EDAnalyzer module is written to write out all the necessary information required for the physics analysis to a flat Ntuple file called **FunAOD** that can be used for further physics analysis. 
- A CMS configuration file loads all the required modules necessary for producing the FunAOD.

<br>

To extract information from the complicated AOD data format, a module called EDAnalyzer is written that allow read-only acecss to the Event. It is written in C++.

## Requirements for the pipeline setup

The CMS-OpenData-Pipeline has certain requirements:

1. Docker should be up and running in the local machine. Alternatively, CMS-OpenData Virtual Machine works as well. (It is recommended not to use the VM as it is painfully slow)
2. CMS Offline Software Framework - CMSSW should be set up in the docker container.
3. MiniConda or AnaConda should be installed in your local system.
4. ROOT(6.20 or higher) must be installed in the local machine.
5. Linux-based systems are preferred, Windows systems are not recommended as docker has compatibility issues with Windows. 
