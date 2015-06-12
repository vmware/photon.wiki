## Photon Install - Prerequisites
In order to install and start using Project Photon with VMware Fusion the following pre-requisites must be satisfied: 

Either  download  the  latest Photon ISO  from [here](https://vmware.github.io/photon) or clone  the GitHub  Photon  repository and build the ISO using the instructions found on the [GitHub repo](https://github.com/vmware/photon/blob/master/docs/build-photon.md). 
 
This guide is based on the version 7.1.1 of VMware Fusion Professional as per the Screenshot below.  Our recommendation is to always use the latest version; although, anything from v7.0 onwards should work as advertised. Keep in mind, that Photon is being released, initially, as a tech preview – as such, should you encounter any issues, please let us know @VMwarePhoton. 

## Downloading Photon
As per the pre-requisites download the latest ISO image from [here](https://vmware.github.io/photon) or clone the GitHub Photon repository and make the ISO

## Installing Photon from an ISO Image
With  the  latest  ISO  image downloaded into a folder of your choice, open VMware Fusion and from the File Menu, select "New.” The following screen will appear:

Double click on the “Install From disk or image” option from the left hand side of the screen. Drag the “Photon.iso” file, from the folder where you’ve saved it, onto the “Create New Virtual Machine” window. The  screen should look similar to the following:

Select the “Photon.iso” file, by clicking on it and ensuring that it is highlighted, then, click “Continue.” You will now be prompted for the selection of the Operating System to be used to create the Virtual Machine.

First, select “Linux,” in the left panel, then, select “Other Linux 3.x kernel 64bit,” as shown below: 

Click Continue.  Before finishing the Photon Virtual Machine Creation, we strongly recommend that you 
customize the Virtual Machine and remove any unwanted devices that are not needed for a container runtime environment.

To remove unnecessary devices, from the screen shown below, select “Customize Settings.”

Choose a name for your Virtual Machine and the folder into which you would like to create the Virtual Machine. If the default folder of “Virtual Machines” is  acceptable, click “Save”. A new screen will appear, as per below, that will allow virtual hardware customization to the new Virtual Machine:

It is our recommendation that the following components are removed, since they’re not used by Project Photon:

* Select “Sound Card” and un-tick the “Connect Sound Card” option and then select “Show All”
* Select “Camera” and press the “Remove Camera” button in the bottom, left-hand corner and then select “Show All”
* Select “Printer” and press the “Remove Printer Port” button in the bottom, left-hand corner and then select “Show All”
* Select “USB & Bluetooth” and un-tick the “Share Bluetooth devices with Linux” setting and then select “Show All”
* Select “Display” and un-tick the “Accelerate 3D Graphics” option and then select “Show All”
* Select “Advanced” and tick the “Pass Power Status to VM” option and then select “Show All”

Now that we have removed the unnecessary  components, we can optimize the compute resources available to the 
Photon Virtual Machine. Container Runtime resources should be adjusted to align with the size of containers running inside them. For the purpose of testing and education we recommend the following settings as a baseline:


**Please  Note:** Ensure that “Enable Hypervisor Applications in this Virtual Machine” under the “Advanced” drop-down is deselected, as this is not supported in a container runtime environment.

At this stage, we have now made all the necessary customizations and we are ready to begin the installation 
process. Return to the Fusion main menu, select the Photon Virtual Machine and press the “Play” button to 
power on the host and start the installation.

Within a few seconds the Project Photon Installer Boot Menu will appear.

Select "Install" to proceed with installation. 

You will, then, be presented with four installation options. Each install option provides a different runtime environment for different requirements and usage:

* Photon OS (Micro): Photon Micro is a completely stripped down version of Photon that can serve as an application container, but doesn’t have sufficient packages for hosting containers. This version is only 
suited  for  running  an application as a container. Due to the extremely limited set of packages installed, this might be considered the most secure version.
* Photon Container OS (Minimum): Photon Minimum is a very lightweight version of the container host runtime that is best suited for container management and hosting. There is sufficient packaging and functionality to allow most common operations around modifying existing containers, as well as being a highly-performant and full-featured runtime. 
* Photon Full OS (All): Photon Full includes several additional packages to enhance the authoring and packaging of containerized applications and/or system customization. For simply running containers, 
Photon Full will be overkill. Use Photon Full for developing and packaging the application that will be run as a container, as well as authoring the container, itself. For testing and validation purposes, 
Photon Full will include all components necessary to run containers. 
* Photon Custom OS: Photon Custom provides complete flexibility and control for how you want to create a specific container runtime environment. Use Photon Custom to create a specific environment that might add incremental & required functionality between the Micro and Minimum footprints or if there is specific framework that you would like installed.

For the purposes of this how-to guide, select “Option 3 – Photon Full OS (All)” this will install the most complete set of Photon packages. Once Option 2 is highlighted, press the Enter on your keyboard.

You will now be prompted for a hostname, as per the screenshot below: 

Enter a hostname of your choosing and press “Enter”.  You will now be prompted for a root password: 

Select  a  password  of  your  choosing. 

**Please Note**:  Photon TP1 will not ask for you to verify your password; enter it carefully. Also, Photon will not permit commonly used, dictionary words to be set as the root password. 

The installation process will now begin.

Typically, a “Full” install  will  take  approximately  30-60  seconds  to  complete. Once the install is complete you will get a confirmation prompt on the screen stating “Congratulations, Photon has been installed in xx secs, Press any key to continue to boot...” Pressing any key will reboot the system and load Photon.

As the boot process begins, you will see a loading screen before you are taken to a root login command prompt.

Since, at this point, root is the only user, enter “root” as your user and, when prompted, enter the password for "root." Enter as per the install and you will then be taken to the command prompt.

You have now successfully setup Project Photon and are ready to use your container runtime environment!

## Installing a Containerized Application to Help Demonstrate Capability

Now that you have your container runtime environment up and running, you may be wondering, “what  can I do now?” A command prompt is not the most exciting result! To help demonstrate the ease in which you can  deploy a containerized application, we will showcase how you can quickly get a Web Server up and running.

For this example, we will use the popular open source Web Server Nginx. The Nginx application has a customized VMware package and published as a dockerfile and can be downloaded, directly, through the Docker module from the Docker Hub.

To run Docker from the command prompt, enter the command below to initialize the Docker engine:
`systemctl start docker`

To ensure Docker daemon service runs on every subsequent VM reboot, enter:
`systemctl enable docker`

Now the Docker daemon service is running. It is a simple task to "pull" and start the Nginx Web Server container from the Docker Hub; to pull down and start the container enter:
`docker run - d - p 80:80 vmwarecna/nginx`

This will then pull the Nginx Web Server files and appropriate dependent containers to ensure this containerized application can run.  You will see a screenshot similar to below, as the container and dependencies are downloaded and the container is prepared to run: 

![Downloading a container in Photon](https://cloud.githubusercontent.com/assets/11306358/8112952/baccdbe8-1030-11e5-8092-a4b8a530c0a4.JPG)

Once “docker run” process is completed, you will be returned to the command prompt. You now have a fully active website up and running through typing just a single command within Project Photon using containers.

To test that your Web Server is active, we need to get the IP address of the Project Photon Virtual Machine.
To get  the  IP address,  enter the  following  command:
`ifconfig`

This  will  now  display  a  list of  adapters  connected  to the  virtual machine.  Typically, the web server daemon will be bound on “eth0."

Start a browser on your host machine and enter the IP address of your Project Photon Virtual Machine.  The following screen will appear and that will show that your web server is active: 

![Container running on Photon](https://cloud.githubusercontent.com/assets/11306358/8112946/bac1f7be-1030-11e5-81cb-2200308f11fe.JPG)

You  can  now run any  other containerized  application  from Docker Hub  or  your  own  containerized  application  within  Project Discus.

# We hope you enjoy using Photon as much as did creating it!

