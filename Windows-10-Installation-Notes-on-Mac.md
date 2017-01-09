## **Installation notes for Windows 10 on Mac**

The installation of OpenFOAM on Windows 10 on a Mac machine is possible through Bootcamp and Parallels.

OpenFOAM requires hardware virtualization to run. Although it is enabled by default on most PCs, Mac machines require an additional step once you are through with the [Windows 10 Installation Notes](https://github.com/ladybug-analysis-tools/butterfly/wiki/Windows-10-Installation-Notes).

## **Using Bootcamp**

0. Shut down (wait 10 seconds for a deep shut down).
1. Boot onto MAC OS.
2. Go to System preference, Start up disk.
3. Click the lock to make changes.
4. Select your Bootcamp partition.
5. Click Restart.
6. Find the OF_Container_start shortcut on your Desktop and open it as Administrator.
Default should be stated as running on the docker console.

## **Using Parallels**

0. Prior to start your Windows 10 virtual machine, go to Settings, Hardware, CPU & Memory.
1. Go to Advanced Settings and tick "Enable nested virtualization" and "Enable PMU virtualization".
2. Start your Windows 10 virtual machine.
3. Find the OF_Container_start shortcut on your Desktop and open it as Administrator.
Default should be stated as running on the docker console.


These guidelines were noted for installing OpenFoam and running Butterfly on a late 2015 Macbook Pro.