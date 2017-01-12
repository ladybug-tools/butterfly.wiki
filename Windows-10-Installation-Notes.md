## Installation notes on Windows 10

In order to install OpenFOAM and Butterfly correctly on Windows 10 you need to do the following:

I. Install OpenFOAM (http://www.openfoam.com/download/release-history.php) and accept all installations.

II. Install Grasshopper Phyton: drop down "phyton.gha"(http://www.food4rhino.com/app/ghpython) to grasshopper screen,

III. Open Butterfly "install" file (https://github.com/ladybug-analysis-tools/butterfly/blob/master/plugin/grasshopper/samplefiles/installer.gh) with grasshopper. 
It will take some to draw back all the components and script files.

IV. Open  "Docker Quick Start Terminal" as an administrator
it will start "default",

then write:

cd /c/ 
  press enter 
cd *x86* 
  press enter
cd ESI/OpenFOAM/1612/Windows/scripts 
  press enter, then write:

docker load -i of_v1612plus_centos66.tar

press enter, it will load OF into docker.

V. Run "OF_Env_Create" (on desktop) as an administrator.

VI. Run "Rhino" as "administrator", very very important (you can automate it with changing compatibility settings-
https://github.com/ladybug-analysis-tools/butterfly/issues/142#issuecomment-270950371)

lastly dont forget that: 

I. Rhino units should be in "meters"(Butterfly does this, however you may need to do this, otherwise you may get snappyhexmesh error.

II. On every restart of pc, first run "OpenFOAM_start" (on desktop) as sn administrator (we can automate this process but,

we want user to see if there is something wrong)

thats it, there will be a tutorial video soon!!!