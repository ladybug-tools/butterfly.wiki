# **Tips for Installing OpenFoam in Windows 10**

In order to install OpenFOAM and Butterfly correctly on Windows 10 you need to do the following:

1. Visit the [OpenFOAM for Windows](http://www.openfoam.com/download/release-history.php) site and scroll down to v1606 files. There will be three installation files, download all three and run the "Installer.exe" file.

2. If you do not have Grasshopper Python already installed, then download it from [this link](http://www.food4rhino.com/app/ghpython). Drag and drop the downloaded file to grasshopper screen.

3. Download Butterfly by downloading the "installer.gh" file from [this link](https://github.com/ladybug-analysis-tools/butterfly/blob/master/plugin/grasshopper/samplefiles).

4. Find "Docker Quick Start Terminal" on your desktop and double click on it. If you get an error message, right click and select "Run as administrator". You should see a black window with "Start interactive shell" in white text. Once you have this window you can type the following commands to start OpenFoam:
* Write: cd /c/ 
* Press Enter
* Write: cd *x86*
* Press Enter
* Write: cd ESI/OpenFOAM/1606/Windows/Scripts
* Press Enter  
* Write: docker load -i of_v1606plus_centos66.tar

5. Keep "Docker Quick Start Terminal" open, then go to your desktop and find an icon for "OF_Env_Create". Right click on "OF_Env_Create" and select "Run as administrator. A new terminal will open and Autorun commands to install OpenFoam. Once installation is completed the terminal will close on it's own.

6. Run "Rhino" as "administrator", very very important (you can automate it with changing compatibility settings-
https://github.com/ladybug-analysis-tools/butterfly/issues/142#issuecomment-270950371)

Other Helpful Tips

I. Rhino units should be in "meters"(Butterfly does this, however you may need to do this, otherwise you may get snappyhexmesh error.

II. On every restart of pc, first run "OpenFOAM_start" (on desktop) as sn administrator (we can automate this process but,

we want user to see if there is something wrong)

thats it, there will be a tutorial video soon!!!