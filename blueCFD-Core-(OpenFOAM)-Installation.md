-----

In order to use butterfly, you need to install [blueCFD-Core](http://bluecfd.github.io/Core/), which is an build of OpenFOAM that runs natively in Windows. The current release of Butterfly works with **blueCFD-Core 2017-2** which can be downloaded from [this page](http://bluecfd.github.io/Core/Downloads/#bluecfd-core-2017-2). Once you download the file, follow the installation instructions in [this video](https://www.youtube.com/watch?v=nl7er2t-TnU) or the step-by step instructions below.

[![Click to watch the video](https://user-images.githubusercontent.com/5567574/52672058-acedc780-2eea-11e9-9098-06b2431ae4d4.png)](https://www.youtube.com/watch?v=nl7er2t-TnU)

-----

## Prerequisites
To run blueCDF-Core, you must:
* Be running Windows 10 or Windows 7
* Be running the 64-bit version of the operating system
* Have administration privileges

## Installation Procedure
1. Run the blueCDF-Core executable, which is download-able from [this page](http://bluecfd.github.io/Core/Downloads/#bluecfd-core-2017-2). It is ok to use default installation options for everything, though you may want to customize some of them.  The video above explains what many of these options are.  Please note that the installation process can take several minutes.

2. When the installation is complete, you will see the following shortcuts on your desktop:
![image](https://user-images.githubusercontent.com/5567574/52673039-8bdaa600-2eed-11e9-9a2a-480690c2110f.png)
Please click on the one labeled `blueCFD-Core 2017 (Start Menu)`. You will see the following shortcuts appear:
![image](https://user-images.githubusercontent.com/5567574/52673134-ce03e780-2eed-11e9-9fd6-a40df7451bf4.png)

3. Right-click on the `blueCFD-Core terminal` shortcut and select "Run as administrator."  A terminal will pop up and a series of commands will run.

4. Once the the command reads "Environment is ready", it is safe to close out of the terminal and you have now successfully in stalled blueCDF-Core!

*Note: There is no need to follow any of these steps when running butterfly from Rhino.  These steps only must be run once to set up blueCDF-Core and you should not have to run them again.*