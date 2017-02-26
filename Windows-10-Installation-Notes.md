# **Installing OpenFoam on a PC using Windows 10**

1. Visit the [OpenFOAM for Windows](http://www.openfoam.com/download/release-history.php) site and scroll down to v1612 files. There will be three installation files, download and run the "Installer.exe" file.

2. If you do not have Grasshopper Python already installed, then download it from [this link](http://www.food4rhino.com/app/ghpython). Drag and drop the downloaded file to grasshopper screen.

3. Download Butterfly by downloading the "installer.gh" file from [this link](https://github.com/ladybug-analysis-tools/butterfly/blob/master/plugin/grasshopper/samplefiles).

4. Find "Docker Quick Start Terminal" on your desktop and double click on it. If you get an error message, right click and select "Run as administrator". You should see a black window with "Start interactive shell" in white text. Once you have this window, type the following commands and hit enter after each line item:
> * cd /c/ 
> * cd *x86*         (or 'Program Files (x86)')
> * cd ESI/OpenFOAM/1612/Windows/Scripts
> * docker load -i of_v1612plus_centos66.tar

5. Keep "Docker Quick Start Terminal" open, then go to your desktop and find an icon for "OF_Env_Create". Right click on "OF_Env_Create" and select "Run as administrator. A new terminal will open and Autorun commands to install OpenFoam. Once the installation is completed the terminal will close on it's own.

6. Run "Rhino"/"Dynamo" as "administrator", very very important. You can automate Rhino with changing [compatibility settings](https://github.com/ladybug-analysis-tools/butterfly/issues/142#issuecomment-270950371)

## Other Helpful Tips

1. Rhino units should be set to "meters". Butterfly should autocorrect units, however, if you receive an error, then you may need to manually change units.

2. Note that you must select "OpenFOAM_start" on your desktop and right-click to "Run as Administrator" after each computer restart. You must have OpenFoam running in the background prior to running a CFD simulation using Rhino/Dynamo and Butterfly.

3. In case you have an issue that Hype-V is running and Virtual Machine can not start please use [this trick](http://superuser.com/a/1091417) to switch it off:
 run cmd.exe as administrator and execute this command:
> `bcdedit /set {current} hypervisorlaunchtype off`

  If you need Hyper-V again, run this command from a cmd, started as admin:

  > `bcdedit /set {current} hypervisorlaunchtype auto`


Tutorial video coming soon!!!