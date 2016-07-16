## 0. Introduction

Thank you for helping us with testing the beta version of Butterfly. The current version works from inside Grasshopper but there will be a similar plugin for Dynamo soon. This page should help you to get started with the installation and testing the current development. We appreciate your comments in every aspect of the development.

## 1. Install OpenFOAM

In order to use buttefly you need to install OpenFOAM for Windows.The current release of buttefly works with **OpenFOAM v+3.0** which can be downloaded from [this page](http://www.openfoam.com/download/release-history.php). Once you downloaded the file follow the instllation instruction form [this page](http://www.openfoam.com/download/install-windows.php) and make sure OpenFOAM is instlled on your machine correctly. We haven't tested buttefly with the latest version of OpenFOAM for Windows but if you feel adventrous enough please go a head and give it a try. You probably need to change [container name in the source code](https://github.com/mostaphaRoudsari/Butterfly/blob/master/butterfly/runmanager.py#L33-L52) from 'of_plus_300' to the new container name to get it to work.

## 2. Install Butterfly
Butterfly is still in very early stages of development and will be updated frequently. Hence we tried to develop a workflow that you can easily update the installation on your machine frequently from inside Grasshopper. To get started with the installation download [this grasshopper definition](https://github.com/mostaphaRoudsari/Butterfly/blob/master/plugin/grasshopper/samplefiles/installer.gh?raw=true). There is a single component inside the file that downloads butterfly files to your computer. The files are consisted of butterfly source code and butterfly userobjects.

![installer](https://raw.githubusercontent.com/mostaphaRoudsari/Butterfly/master/plugin/grasshopper/resources/installer.png)

First time that you open the file it will try to download and install the files on your machine automatically. Butterfly library will be downloaded under "C:\Users\[username]\AppData\Roaming\McNeel\Rhinoceros\5.0\scripts\butterfly" and userobjects will be copied to the userobjects folder. Default set up is under "C:\Users\[username]\AppData\Roaming\Grasshopper\UserObjects".

Once the download is completed successfully you should see butterfly tab added to Grasshopper. Yes! The icons didn't make it to the beta release. :|

![butterfly.png](https://raw.githubusercontent.com/mostaphaRoudsari/Butterfly/master/plugin/grasshopper/resources/butterflytab.png)


If you don't see the tab or all the components close Grasshopper and run "UnloadGrasshopperPlugin" command in Rhino and run Grasshopper command again. This should reload the userobjects.

## 3. Testing the sample files
There are currently two sample files that roughly demonstrates two different approaches for preparing you model for OpenFOAM. The process of meshing and running the analysis is the same for both workflows.

### 3.1. Preparing the case

#### 3.1.1. Outdoor analysis
The outdoor analysis workflow let's you create an OpenFOAM case from a wind tunnel. The size of the wind tunnel is calculated based on the heights of the test geometries. You can use windTunnelParameters component to adjust the size if necessary. The boundary conditions for inlet, outlet, sides, top and ground surfaces are set by butterfly. You can currently change the wind speed and wind direction and also assign refinement levels which will be used for meshing. You can download the file form [this link](https://github.com/mostaphaRoudsari/Butterfly/blob/master/plugin/grasshopper/samplefiles/outdoor_airflow.gh?raw=true) or check the [case folder](https://github.com/mostaphaRoudsari/Butterfly/tree/master/etc/OpenFOAM_Sample_Files/outdoors_airflow) on github.


![](https://raw.githubusercontent.com/mostaphaRoudsari/Butterfly/master/plugin/grasshopper/resources/00_create_windtunnel.png)

#### 3.1.2 Indoor analysis
For indoor cases you need to create the butterfly surfaces for each group of surfaces with similar boundary condition. You can use one of the default boundaries or create your own. In case you're creating a new boundary condition you need to provide boundary condition for k, epsilon, U, p and nut.
![](https://raw.githubusercontent.com/mostaphaRoudsari/Butterfly/master/plugin/grasshopper/resources/00_create_butterfly_surfaces.png)

Once you have all BFSurfaces you can put them together as a case. You also need to provide the blockMesh using a box which is slightly bigger than the geometries (finding the box will be automated in the next release and will be an optional input). You can download an example file form [this link](https://github.com/mostaphaRoudsari/Butterfly/blob/master/plugin/grasshopper/samplefiles/indoor_airflow.gh?raw=true) or check the [case folder](https://github.com/mostaphaRoudsari/Butterfly/tree/master/etc/OpenFOAM_Sample_Files/indoor_airflow_0) on github.
![](https://raw.githubusercontent.com/mostaphaRoudsari/Butterfly/master/plugin/grasshopper/resources/01_createBFCase.png)

### 3.2. Meshing
There are two required steps for meshing which follows OpenFOAM standard workflow. The first step is blockMesh which follows by running snappyHexMesh. You need to have OpenFOAM for Windows installed and have the container running on your machine to be able to use these components otherwise you will receive an error that asks you to run the bat file.

![](https://raw.githubusercontent.com/mostaphaRoudsari/Butterfly/master/plugin/grasshopper/resources/02_meshing.png)

After running each step in meshing you can read the report inside the component or use loadMesh component to load the created mesh into Grasshopper. If you're dealing with a very large case then you probably better off using ParaView as loading the mesh to Grasshopper can drastically slow down your machine.

![](https://raw.githubusercontent.com/mostaphaRoudsari/Butterfly/master/plugin/grasshopper/resources/03_loadMesh.png)

You can set-up the parameters for snappyHexMesh use snappyHexMeshDict component. The refinement values are already set when you were creating the butterfly surfaces. Once you're satisfied with the results of meshing you can checkMesh and update fvScheme based on maxNonOrthogonality.

![](https://raw.githubusercontent.com/mostaphaRoudsari/Butterfly/master/plugin/grasshopper/resources/04_checkMesh.png)

### 3.3. Solve the case
Currently you can only run simpleFoam from inside Grasshopper. This will change in the next release. At this point you can change a number of parameters from runDict, set residualControl values and add probes to the study. You can load the probes later and visualize them in Grasshopper.

![solve case](https://raw.githubusercontent.com/mostaphaRoudsari/Butterfly/master/plugin/grasshopper/resources/05_solver.png)

Warning: Do **NOT** close the window while the analysis running. It will keep the analysis open in the background. If you want to exit press ctrl + c and that will finish the run.

### 3.4. Results visualization
Once the analysis is over you can load the probes using loadProbes component. You can also use ParaView for better visualization of the results.

![loadProbes](https://raw.githubusercontent.com/mostaphaRoudsari/Butterfly/master/plugin/grasshopper/resources/06_resultVisualization.png)

![load results in ParaView](https://pbs.twimg.com/media/CmoiYC7UMAAbt7C.jpg:large)


## 4. Comments, suggestions, bugs

**We need your input on almost everything! How do you like the current workflow? How do you think the workflow can be improved? What are your thoughts on default boundary conditions. Do you have a set of boundary conditions that you think we should add to the library? What are the values that you think you need to have access to from inside Grasshopper and you currently don't? What will be your wish for the next release?**

Please [open an issue](https://github.com/mostaphaRoudsari/Butterfly/issues) for your comments, suggestions and bug reports so other users can also add their inputs. We will get back to you as soon as we can.

## 5. Do you Python?
Butterfly also has a [Python API](http://mostapharoudsari.github.io/Butterfly/doc/) which let's you to create your own components or modify the butterfly case with typing a couple of lines. Here is the API documentation. You can double click on any of the components to see an example! I will try to provide more examples in the near future.
