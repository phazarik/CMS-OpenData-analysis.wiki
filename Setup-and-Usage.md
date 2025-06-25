The CMS-OpenData-Pipeline is developed by the Experimental High Energy Physics group at IISER-Pune. The pipeline is capable of making custom Ntuples called **FunAODs** consisting of high-level physics objects (for e.g: electrons, muons, jets) from Run 1 AODs and Run 2 miniAODs.

# Setting up and the pipeline in the Docker container

To set up the CMS-OpenData-Pipeline in the docker container, clone the GitHub repository onto the Docker container. The repository should be cloned into the /code/CMSSW_5_3_32/src/ directory in the Docker container. The following command shall clone the repository:

```bash
git clone https://github.com/phazarik/CMS-OpenData-analysis.git
```

# Making a FunAOD:

Let us see how can we make a simple FunAOD:

1. Navigate to the CMS-OpenData-Pipeline’s AOD2FunAOD directory. The directory path is given as: /code/CMSSW_5_3_32/src/CMS-OpenData-analysis/AOD2FunAOD/Test. 

2. In this directory you’ll find a python file named `testntuple.py`, which we will be using for our test problem. There shall also be a C++ source file named `testntuplemaker.cc` that will be used by the python file in the `../src/` directory. You can access these files and make changes later.

3. Now, let us produce a custom Ntuple that will contain high-level muons. For that we’ll have to compile the source code before we can exeute it. To compile the files, one has to
run the following command:

