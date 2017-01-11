# Getting started
It's pretty straight forward, you download the source, you import the source as a new project, make some trivial configurations and then you start develope your game.
## Download Nostalgi2D
Download the [zip](https://github.com/madebykrol/Nostalgi2D/archive/master.zip) file and unpack it into your destination projectfolder. It should look something similar to this:
![Project Source Structure](https://i.imgur.com/QoL7M28.png)

## Setting up your project
Open up your favorite Java / Android IDE, android studio is recommended.
Create a new Project by importing the project from the folder where you unpacked the Nostalgi2D source
![](https://i.imgur.com/ko5rfAI.png)
Locate your folder and import it. If you are using android studio it will automatically create a new project and download all dependencies using gradle.

## Setting up assets for cross platform builds
What you have to do to build and run a desktop project is linking your resources by setting the working directory to android/assets by editing the run configuration for the DesktopLauncher.
![](https://i.imgur.com/kl1ES4A.png)

***

Once these steps are done you can now run the example game by running the desktop launcher. Next step is to download and install Tiled and start designing and developing your game using Nostalgi2D