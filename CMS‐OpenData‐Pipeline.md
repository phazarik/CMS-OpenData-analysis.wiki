## Overview


## Design

<p align="center"> 
<img src="https://github.com/xondikoi03/xondikoi03/blob/main/Resources/Flowchart.png" alt="flow" height=500>
</p>

- The pipeline consists of a AOD for Run 1 and miniAOD for Run 2 as an input file. 
- An EDAnalyzer module is written to write out all the necessary information required for the physics analysis to a flat Ntuple file called **FunAOD** that can be used for further physics analysis. 
- A CMS configuration file loads all the required modules necessary for producing the FunAOD.

<br>

### EDAnalyzer: AOD2FunAOD

To extract information from the AOD data format, a module called [EDAnalyzer](https://github.com/phazarik/CMS-OpenData-analysis/blob/main/AOD2FunAOD/src/MasterNTupleMaker.cc) is written that allow read-only acecss to the Event. It is written in C++. The following information is then writes the following information to the FunAOD:

1. Particle Flow Candidates
2. Reconstructed Jets
3. Reconstructed Muons
4. Reconstructed Electrons
5. Reconstructed Photons
6. Generator-Level Particles (only AODSIM)
7. Generator-Level Jets (only AODSIM)

### EDAnalyzer: miniAOD2FunAOD

To extract information from the miniAOD data format, a [EDAnalyzer](https://github.com/phazarik/CMS-OpenData-analysis/blob/main/miniAOD2FunAOD/src/miniNtupleMaker.cc) is written that allow read-only acecss to the Event. It is written in C++. The following information is then writes the following information to the FunAOD:

1. Reconstructed Jets
2. Reconstructed Muons
3. Reconstructed Electrons
4. Reconstructed Photons
5. Generator-Level Particles (only miniAODSIM)
6. Generator-Level Jets (only miniAODSIM)

### CMS configuration files

The [CMS configuration files](https://github.com/phazarik/CMS-OpenData-analysis/blob/main/AOD2FunAOD/python/masterntuplemaker_cfg.py) define the EDAnalyzer modules to be loaded, the configurable parameters and the order the events will run. The configuration files are written in Python.

<br>

In this particular pipeline the CMS Configuration file defines the following:

1. Input AOD/AODSIM or miniAOD/miniAODSIM file to be accessed in the CMS open database.
2. Detector alignment and caliberation (AlCa) modules.
3. Number of events to analyze.
4. Whether it is a collision or simulated dataset.
5. The center of mass energy of collision (**7 TeV** or **8 TeV** - only for **AOD2FunAOD**).
6. Output FunAOD file.

The configuration files are executed using cmsRun, a CMSSW executable that loads all the required modules during runtime.

### The flat Ntuple: FunAOD

The output file produced by the pipeline is a flat Ntuple called **FunAOD** which is a ROOT flat tree. A flat tree is a structure that can be read by standalone ROOT, without requiring any additional libraries. This particular flat tree stores event level information of reconstructed as well as generator level particles. This FunAOD can be directly used for analysis of physics objects. This particular flat tree contains leaves which stores all the properties of the particles extracted from AOD or miniAOD. The FunAOD has a structure similar to the [nanoAOD](https://iopscience.iop.org/article/10.1088/1742-6596/1525/1/012038) format, but is much simpler in structure. The average size of the FunAOD is 0.5 - 1.5 GB (depending upon the number of events).
