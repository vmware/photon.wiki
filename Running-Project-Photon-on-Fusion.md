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
* Select “Camera” and press the “Remove Camera” button in the bottom left hand corner and then select “Show All”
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

UNDER CONSTRUCTION