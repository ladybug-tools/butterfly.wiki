## 0. Introduction

Butterfly is python library to create and execute OpenFOAM cases. This page discusses how you can use butterfly from the Butterfly plugin for [Dynamo](http://dynamobim.org/). We appreciate your comments. Let us know your thoughts on [github](https://github.com/ladybug-analysis-tools/butterfly/issues/new).

![installer](./img/indoor_cfd_study_dynamo_butterfly_2.png)
<sub>Follow [Ladybug Analysis Tools](https://twitter.com/ladybug_tools) on twitter or like [the page on Facebook](https://www.facebook.com/LadybugAnalysisTools/) to get the latest updates.</sub>

## 1. Installing OpenFOAM

In order to use butterfly you need to install [OpenFOAM for Windows](http://www.openfoam.com/download/install-binary-windows.php).The current release of Butterfly works with **OpenFOAM v1612+** which can be downloaded from [this page](http://www.openfoam.com/download/release-history.php). Once you download the file, follow the installation instruction from [this page](http://www.openfoam.com/download/install-binary-windows.php).

**You need to use an administrative account which has no white spaces in the username.**

If you are using Windows 10 please follow [those steps](https://github.com/ladybug-analysis-tools/butterfly/wiki/Windows-10-Installation-Notes).

**Read [OpenFOAM installation procedure and prerequisites](http://www.openfoam.com/download/txt/openfoam-windows-readme_v1612+.txt) carefully and make sure that OpenFOAM is installed correctly before moving forward. You won't be able to run CFD analysis if OpenFOAM is not installed correctly.**

![OpenFOAM for Windows](./img/openfoam_for_Windows.PNG)


## 2.1. Installing Butterfly
You can install butterfly from Dynamo package manager. In Dynamo click on `Packages` tab and select `Search for a Package...`.

![installer](./img/install_butterfly_dynamo.png)

Search for butterfly and install the latest version.

![installer](./img/install_butterfly_dynamo_2.jpg)

Once the installation is completed successfully you should see butterfly tab added to Dynamo.

![butterfly.png](./img/butterflytab_dynamo.png)

## 2.2. Installing MeshToolkit
Butterfly is using `MeshToolkit` package to mesh the geometries. At some point MeshToolkit will be installed with Dynamo's installation. Until then you need to install MeshToolkit separately following the similar steps as [2.1](https://github.com/ladybug-analysis-tools/butterfly/wiki/Getting-started-with-butterfly-in-dynamo#2-1-installing-butterfly).

![installer](./img/install_meshtoolkit_dynamo.png)

## 3. Getting Started with Butterfly
**In order to use Butterfly you need to run Revit as an administrator otherwise you will get an error when you're trying to create a butterfly case.** If you're not using an admin account close Dynamo and Revit and run it as administrator.

A number of sample files are available in the installation folder which demonstrate different approaches to use butterfly. Here we cover the two most typical workflows for preparing you model in Butterfly. The process of meshing and running the analysis is the same for both workflows.

### 3.1. Preparing the case
First step is to prepare the OpenFOAM case folder. The process is explained for outdoor and indoor analysis separately.

#### 3.1.1. Outdoor analysis
The outdoor analysis workflow lets you create an OpenFOAM case from a wind tunnel. The size of the wind tunnel is calculated based on the heights of the test geometries and windTunnelParameters. You can use windTunnelParameters component to adjust the size if necessary. The boundary conditions for inlet, outlet, sides, top and ground surfaces are set by Butterfly. You can change wind speed and wind direction, add refinement regions and set up grading.

![Wind Tunnel Preparation](./img/00_create_windtunnel_dynamo.png)

#### 3.1.2 Indoor analysis
For indoor cases, you need to create the butterfly geometries for each group of geometries with similar boundary condition. You can use one of the default boundaries or create your own boundary. Once you have all *butterfly geometries* you can put them together as a `Case`.

![Create butterfly geometries](./img/00_create_butterfly_surfaces_dynamo.png)

### 3.2. Meshing
There are two required steps for meshing in butterfly which follows OpenFOAM standard workflow. The first step is `blockMesh` which is followed by running `snappyHexMesh`. Before running the meshing components you need to have the OpenFOAM docker container running otherwise you will receive an error. You may need to run the Rhino and OpenFoam container as an administrator.

Use `decomposeParDict` component to run `snappyHexMesh` in parallel. Butterfly currently supports `scotch` and `simple` modes.

<sub>Check [these discussions](https://github.com/ladybug-analysis-tools/butterfly/issues?q=label%3A%22OpenFOAM+installation+issues%22+is%3Aclosed) for troubleshooting in case you get an error message.</sub>

![](./img/meshing_dynamo.png)

After running each step of meshing you can read the report from the readMe! output. You can also use `loadMesh` component to load the mesh into Dynamo. If you're dealing with a very large case then you are probably better off using ParaView. Loading a heavy mesh to Dynamo can take a lot of memory.

![](./img/load_blockMesh_dynamo.png)

Use `snappyHexMeshDict` component to set-up the parameters for snappyHexMesh. The refinement values are already set in [the previous step](#31-preparing-the-case). Once you're happy with the mesh density and quality you can move forward to run the analysis. You can also use `checkMesh` component to check the mesh quality.

### 3.3. Running the Case
#### 3.3.1 Creating a Recipe
The next step before running the analysis is to use pick the right recipe for your analysis. Currently, Butterfly supports two recipes. `Steady Incompressible` recipe uses `simpleFoam` and `Heat Transfer` recipe uses `buoyantBoussinesqSimpleFoam`. You can customize `turbulenceProperties`, `fvSchemes`, `fvSolution`, `residualControl` and `relaxationFactors` for each recipe. You can also create your own recipe [by writing a new class](https://github.com/ladybug-analysis-tools/butterfly/issues/169#issuecomment-275928581).

![recipe](./img/recipe_dynamo.png)

### 3.3.2 Preparing the Solution
For running the analysis you need to create a `solution`. Solution component has several inputs that let you make the final changes to the case or change them while the analysis is running. Similar to `snappyHexMesh` you can run the `solution` in parallel.

![solution](./img/solution_dynamo.png)

### 3.3.3 Preparing Solution Parameters

![solution parameters](./img/solution_parameters_dynamo.png)

`SolutionParameters` is a collection of parameters that can be modified while the analysis is running. In Dynamo you can make the changes before starting a run or after pausing the run. `controlDict`, `probes` are default parameters that can be modified using their separate components, however, you can use `solutionParameter` [with no `s`] component to update any parameter in Case folders.

![solution parameter](./img/solution_parameter_dynamo.png)

### 3.3.3 Running the Analysis and Visualizing Results
You can run the solution by setting `_write` and `run_` to True. Unlike Butterfly in Grasshopper Butterfly in Dynamo doesn't supports real-time results visualization. You can stop the analysis once in awhile by closing the batch window and checking the residual values.

Use `Sample Case` to get the result for a number of test points. If the results are vectors you can use `Visualize Vectors` node to visualize the vectors as geometries.

![result visualization](./img/result_visualization_dynamo_1.png)

![result visualization](./img/indoor_cfd_study_dynamo_butterfly.png)

You can also use other tools outside of Dynamo to visualize the results. The image below shows an example of loading the results in [ParaView](http://www.paraview.org/).

![load results in ParaView](https://pbs.twimg.com/media/CmoiYC7UMAAbt7C.jpg:large)

## 4. Comments, suggestions, bugs

We need your input on almost everything! How do you like the current workflow? How do you think the workflow can be improved? What are your thoughts on default boundary conditions? Do you have a set of boundary conditions that you think we should add to the library? What will be your wish for the next release?

Please [open an issue](https://github.com/ladybug-analysis-tools/butterfly/issues) for your comments, suggestions and bug reports so other users can also add their inputs. We will get back to you as soon as we can.

## 5. Do you Python?
Butterfly also has a [Python API](http://ladybug-analysis-tools.github.io/butterfly/doc/butterfly/) which lets you to create your own components or modify the butterfly case with typing a couple of lines. Here is the API documentation. You can double click on any of the components to see an example! I will try to provide more examples in the near future.
