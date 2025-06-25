The CMS-OpenData-Pipeline is developed by the Experimental High Energy Physics group at IISER-Pune. The pipeline is capable of making custom Ntuples called **FunAODs** consisting of high-level physics objects (for e.g: electrons, muons, jets) from Run 1 AODs and Run 2 miniAODs.

# Setting up and the pipeline in the Docker container

The steps to set up the CMS-OpenData-Pipeline in the docker container are as follows:

1. Clone the GitHub repository onto the Docker container. The repository should be cloned into the /code/CMSSW_5_3_32/src/ directory in the Docker container. The following command shall clone the repository:

```bash
git clone https://github.com/phazarik/CMS-OpenData-analysis.git
```

2. 