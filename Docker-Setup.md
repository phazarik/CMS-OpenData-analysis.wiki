<h1 align="left"> Docker Installation and Setup </h1>

[Docker](https://www.docker.com/) is a container tool that provides the user with a snapshot of a specific CMSSW version to work on your local machine without the requirement for lxplus or a CERN account. For **Run 1**, the docker container containing the `CMSSW_5_3_32` needs to be installed and for **Run 2**, the docker container containing the `CMSSW_7_6_7` needs to be installed.  

This guide shall discuss how to set up the docker container for `CMSSW_5_3_32` and `CMSSW_7_6_7`. For installing the Docker engine in your local machine, a more thorough guide can be found in the [manual](https://github.com/phazarik/CMS-OpenData-analysis/blob/main/Manual.pdf) or visit the Docker [website](https://docs.docker.com/engine/install/).

<h2 align="left"> Setting up the Docker container: CMSSW_5_3_32 </h2>

The `CMSSW_5_3_32` container image is available on [DockerHub](https://hub.docker.com/r/cmsopendata/cmssw_5_3_32-slc6_amd64_gcc472). The installation process for the software environment is discussed below:

1. Fetch the docker container on the local machine using:
```bash
docker pull cmsopendata/cmssw_5_3_32-slc6_amd64_gcc472
```
2. Now let's mount a common file area for sharing files between the docker container and the local machine:
```bash
export workpath=$PWD
mkdir cmsopendata
chmod -R 777 cmsopendata
```
3. Then to run the docker container using the following command:
```bash
docker run -it --name CMSSW_5_3_32 -P -p 5902:5902 -p 6080:6080 -v $workpath/cmsopendata:/code cmsopendata/cmssw_5_3_32-slc6_amd64_gcc472:latest /bin/bash
```
4. The name given to the container is `CMSSW_5_3_32`. After the fetching is done one shall be able to access the CMS offline software environment from here.

> **Note:** Once one uses the `exit` command or closes the terminal mistakenly (which we alldo a lot of times), the docker container needs to be started again.

