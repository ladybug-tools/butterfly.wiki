# **Tips for Installing OpenFoam in Windows 10**

In order to install OpenFOAM and Butterfly correctly on Windows 10 you need to do the following:

1. Visit the [OpenFOAM for Windows](http://www.openfoam.com/download/release-history.php) site and scroll down to v1606 files. There will be three installation files, download all three.

2. If you do not have Grasshopper Python already installed, then download it from [this link](http://www.food4rhino.com/app/ghpython). Drag and drop the downloaded file to grasshopper screen.

3. Download Butterfly by downloading the "installer.gh" file from [this link](https://github.com/ladybug-analysis-tools/butterfly/blob/master/plugin/grasshopper/samplefiles).

4. Open  "Docker Quick Start Terminal" as an administrator
it will start "default",

then write:

cd `/c/`

cd `*x86*`

cd `ESI/OpenFOAM/1606/Windows/Scripts`
  
press enter, then write:

`docker load -i of_v1606plus_centos66.tar`

press enter, it will load OF into docker.

5. Run "OF_Env_Create" (on desktop) as an administrator.

6. Run "Rhino" as "administrator", very very important (you can automate it with changing compatibility settings-
https://github.com/ladybug-analysis-tools/butterfly/issues/142#issuecomment-270950371)

lastly dont forget that: 

I. Rhino units should be in "meters"(Butterfly does this, however you may need to do this, otherwise you may get snappyhexmesh error.

II. On every restart of pc, first run "OpenFOAM_start" (on desktop) as sn administrator (we can automate this process but,

we want user to see if there is something wrong)

thats it, there will be a tutorial video soon!!!