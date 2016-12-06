## 0. Introduction

Butterfly is a plugin for [Grasshopper3D](http://www.grasshopper3d.com/) (and pretty soon [DynamoBIM](http://dynamobim.org/)) that provides an interface to [OpenFOAM](http://www.openfoam.com/) for computational fluid dynamics (CFD) modeling. This page helps you to get started with the installation and testing the current development. We appreciate your comments in every aspect of the development. Let us know your thoughts on [github](https://github.com/mostaphaRoudsari/Butterfly/issues/new).

![installer](./img/residuals_1.png)
<sub>Follow **[Ladybug Analysis Tools](ladybug.tools)** on [@ladybug_tool](https://twitter.com/ladybug_tool)or like [the page on Facebook](https://www.facebook.com/LadybugAnalysisTools/) to get the latest updates.</sub>

## 1. Installing OpenFOAM

In order to use butterfly you need to install [OpenFOAM for Windows](http://www.openfoam.com/download/install-windows.php).The current release of Butterfly works with **OpenFOAM v1606+** which can be downloaded from [this page](http://www.openfoam.com/download/release-history.php). Once you downloaded the file follow the installation instruction from [this page](http://www.openfoam.com/download/install-windows.php).

*Read [OpenFOAM installation procedure and prerequisites](http://www.openfoam.com/download/txt/openfoam-windows-readme_v1606+.txt) carefully and make sure that OpenFOAM is installed correctly before moving forward. You won't be able to run CFD analysis if OpenFOAM is not installed correctly.*

![OpenFOAM for Windows](./img/openfoam_for_Windows.PNG)

## 2. Installing Butterfly
Butterfly is still in very early stages of development and will be updated frequently, therefore, we tried to develop a workflow that you can easily update the installation on your machine frequently from inside Grasshopper. To get started with the installation download [this grasshopper definition](https://github.com/mostaphaRoudsari/Butterfly/blob/master/plugin/grasshopper/samplefiles/installer.gh?raw=true). There is a single component inside the file that downloads butterfly files to your computer. The files consist of butterfly source code and butterfly userobjects.

![installer](./img/installer.png)

The first time that you open the file it will try to download and install the files on your machine automatically. Butterfly library will be downloaded under `C:\Users\[username]\AppData\Roaming\McNeel\Rhinoceros\5.0\scripts\butterfly` and userobjects will be copied to the userobjects folder. Default set up is under `C:\Users\[username]\AppData\Roaming\Grasshopper\UserObjects`.

Once the download is completed successfully you should see butterfly tab added to Grasshopper.

![butterfly.png](./img/butterflytab.PNG)


<sub>If you don't see the tab or all the components close Grasshopper and run `UnloadGrasshopperPlugin` command in Rhino. Then run `Grasshopper` command again.</sub>

## 3. Getting Started with Butterfly
There are currently two sample files that roughly demonstrates two different approaches for preparing you model in Butterfly. The process of meshing and running the analysis is the same for both workflows.

### 3.1. Preparing the case

#### 3.1.1. Outdoor analysis
The outdoor analysis workflow lets you create an OpenFOAM case from a wind tunnel. The size of the wind tunnel is calculated based on the heights of the test geometries. You can use windTunnelParameters component to adjust the size if necessary. The boundary conditions for inlet, outlet, sides, top and ground surfaces are set by Butterfly. You can change wind speed and wind direction, add refinement regions and set upgrading.

![Wind Tunnel Preparation](./img/00_create_windtunnel.png)

Download the Grasshopper file for outdoor analysis from [this link](https://github.com/mostaphaRoudsari/Butterfly/blob/master/plugin/grasshopper/samplefiles/outdoor_airflow.gh?raw=true) or check the case folder [here](https://github.com/mostaphaRoudsari/Butterfly/tree/master/etc/OpenFOAM_Sample_Files/outdoor_airflow) on GitHub.


#### 3.1.2 Indoor analysis
For indoor cases, you need to create the butterfly geometries for each group of geometries with similar boundary condition. You can use one of the default boundaries or create your own boundary. Once you have all *butterfly geometries* you can put them together as a `Case`.

![Create butterfly geometries](./img/00_create_butterfly_surfaces.png)

Download the Grasshopper file for indoor analysis from [this link](https://github.com/mostaphaRoudsari/Butterfly/blob/master/plugin/grasshopper/samplefiles/indoor_airflow.gh?raw=true) or check the case folder [here](https://github.com/mostaphaRoudsari/Butterfly/tree/master/etc/OpenFOAM_Sample_Files/indoor_airflow) on GitHub.

### 3.2. Meshing
There are two required steps for meshing in butterfly similar to OpenFOAM standard workflow. The first step is `blockMesh` which follows by running `snappyHexMesh`. Before running the meshing components you need to have the container running otherwise you will receive an error that asks you to run the bat file.

Use `decomposeParDict` component to set the setting for running `snappyHexMesh` in parallel. Butterfly currently supports `scotch` and `simple` modes.

<sub>Check [this discussion](https://github.com/mostaphaRoudsari/Butterfly/issues/43) for troubleshooting in case you get `Runtime error: Failed to find container id.`</sub>

![](./img/meshing.png)

After running each step in meshing you can read the report inside the component or use loadMesh component to load the created mesh into Grasshopper. If you're dealing with a very large case then you probably better off using ParaView as loading the mesh to Grasshopper can drastically slow down your machine.

![](./img/load_blockMesh.png)

Use `snappyHexMeshDict` component to set-up the parameters for snappyHexMesh. The refinement values are already set in [the previous step](#31-preparing-the-case). Once you're happy with the meshing results use `checkMesh` to check the mesh quality before running the analysis.

![](./img/checkMesh.png)

### 3.3. Running the Case
#### 3.3.1 Creating a Recipe
Butterfly workflow is similar to [Honeybee]() and you need to put a recipe together to run the analysis. Currently, butterfly only has the recipe to solve `Steady Incompressible` cases. You can set the `turbulenceProperties` for each recipe.

![recipe](./img/recipe.png)

### 3.3.2 Preparing the Solution
Once you have the `recipe`, you are all set to run the analysis. In Butterfly, you need to create a `solution`. Solution component has several inputs that let you make the final changes to the case or change them while the analysis is running. Similar to `snappyHexMesh` you can run the `solution` in parallel.

![solution](./img/solution.png)

### 3.3.3 Preparing Solution Parameters
![solution parameters](./img/solution_parameters.png)

`SolutionParameters` is a collection of parameters that can be modified while the analysis is running. `controlDict`, `residualControl` and  `probes` are default parameters that can be modified using their separate components, however, you can use `solutionParameter` [with no `s`] component to update any parameter in Case folders. You can even set the parameter to change during the solution after a certain time-step. Check indoor_airflow example file for an example.

![solution parameter](./img/solution_parameter.png)

### 3.3.3 Running the Analysis and Visualizing Results
Once you're ready, you can run the solution by setting _write_ and _run_ to True. Butterfly supports real-time results visualization which means you can load the results for the `latestTime` while the analysis is running. Click on the image below to watch the video and see the process in action.

[![Live Results Visualization](./img/result_visualization.png)](http://www.youtube.com/watch?v=go0tVc0MG5I)
<sub>In case the image link didn't work click [here](http://www.youtube.com/watch?v=go0tVc0MG5I) to watch the video.</sub>

You can also plot the residuals while the solution is running either inside Grasshopper or in Rhino screen using `Plot Residuals` component.

![Load Probes in Rhino](./img/residuals.png)
<sub> Warning: Do **NOT** close the window while the analysis is running. The container will keep the analysis open in the background. If you want to exit press ctrl + c or change `endTime` in `controlDict` to a small value. </sub>

You can also use other tools outside of Grasshopper to visualize the results. The image below shows an example of loading the results in [ParaView](http://www.paraview.org/).

![load results in ParaView](https://pbs.twimg.com/media/CmoiYC7UMAAbt7C.jpg:large)

## 4. Comments, suggestions, bugs

We need your input on almost everything! How do you like the current workflow? How do you think the workflow can be improved? What are your thoughts on default boundary conditions? Do you have a set of boundary conditions that you think we should add to the library? What will be your wish for the next release?

Please [open an issue](https://github.com/mostaphaRoudsari/Butterfly/issues) for your comments, suggestions and bug reports so other users can also add their inputs. We will get back to you as soon as we can.

## 5. Do you Python?
Butterfly also has a [Python API](http://mostapharoudsari.github.io/Butterfly/doc/) which lets you to create your own components or modify the butterfly case with typing a couple of lines. Here is the API documentation. You can double click on any of the components to see an example! I will try to provide more examples in the near future.
