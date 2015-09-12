# What is Photon OS?
Photon OS is a tech preview of an open source, Linux container host runtime optimized for vSphere. Photon OS is extensible, lightweight, and supports the most common container formats including Docker, Rocket (rkt) and Garden.
Photon OS includes a small footprint, yum-compatible, package-based lifecycle management system – called “tdnf”- and, alternatively, supports an rpm-ostree image-based system versioning.
When used with development tools and environments such as VMware Fusion, VMware Workstation, HashiCorp (Vagrant and Atlas) and production runtime environment (vSphere, vCloud Air), Photon OS allows seamless migration of container based apps from development to production.  

# Introduction
This document explains how to get started using Photon OS as a runtime environment for Linux containers by running Photon OS as a virtual machine within VMware Fusion or VMware Workstation.  This guide will provide step-by-step instructions on downloading Photon OS, provide details of the various install options and provide a walkthrough of installing the full Photon OS distribution. 

Once Photon OS is installed, this guide will also provide instructions on how to demonstrate how simple it can be to deploy a containerized application with Docker and will highlight the installation of a web server simply by running one command!

# Photon OS Install - Prerequisites
In order to install and start using Photon OS with VMware Fusion the following pre-requisites must be satisfied:
* VMware Fusion or VMware Workstation must be installed
* Recommended 2GB of free RAM
* Recommended at least 300MB of free disk space
* Photon OS ISO or OVA

This guide is based on the version 7.1.2 of VMware Fusion Professional as per the Screenshot below.  Our recommendation is to always use the latest version; although, anything from v7.0 onwards should work as advertised.  Keep in mind, that Photon OS is being released, initially, as a tech preview – as such, should you encounter any issues, please let us know on Twitter @VMwarePhoton or on our [GitHub project page](https://github.com/vmware/photon).

![](https://cloud.githubusercontent.com/assets/11306358/9568018/0429361c-4f04-11e5-9e50-8f6ec29bcdf0.jpg)

# Downloading Photon OS
This document covers two options for creating Photon OS virtual machines, when using Photon OS with VMware Workstation or VMware Fusion – either install the OS from an ISO or create a new virtual machine by importing the OVA.

The ISO provides the most flexible option, allowing administrators to create Photon OS instances through the installer. With the ISO, administrators can select one of the predefined installation profiles to simplify deployment. 

The OVA, which is new for Tech Preview 2, on the other hand, trades flexibility for some agility. The OVA can be imported or opened directly from Fusion or Workstation, which makes it quicker to get a Photon OS instance up and running. Also, because the OVA format allows for some specification of the hardware and limits the potential deployment scenarios, the OVA contains some optimizations that make the Photon OS instance boot more quickly and provide more efficient operation. Over time, we’ll incorporate these enhancements into the ISO; but, for now, it’s an easy way to take advantage of some of our platform optimizations. 

We’ve made some changes to the way we package Photon OS. In the initial release, we had only a single ISO – a “one size fits all” approach. We responded to customer feedback and have added a “Minimal ISO” and an OVA. The full ISO contains everything needed to install all flavors of the Photon OS – if you don’t know where to start, grab the Full ISO. The Minimal ISO is much smaller and will create only the “Minimal” installation profile; Minimal has everything you need to run Linux containers in a Photon OS environment and nothing you don’t. The other packaging footprint for Tech Preview 2 is the OVA. The OVA is a pre-installed Photon OS instance ready to be imported into vSphere, Workstation or Fusion. The OVA format allows us to make fixed certain properties of the Photon OS environment and, because of that, optimize the hardware that’s initialized by the kernel and presented within the virtual machine. 

Choose the download that’s right for you and click one of the links below:

* Photon OS, Tech Preview 2 – [Full ISO](https://dl.bintray.com/vmware/photon/iso/1.0TP2/x86_64/photon-1.0TP2.iso)
* Photon OS, Tech Preview 2 – [Minimal ISO](https://dl.bintray.com/vmware/photon/iso/1.0TP2/x86_64/photon-minimal-1.0TP2.iso)
* Photon OS, Tech Preview 2 - [OVA](https://dl.bintray.com/vmware/photon/ova/1.0TP2/x86_64/photon-1.0TP2.ova)

Technically, there are additional ways that you could create a Photon OS instance on Workstation or Fusion – either making the ISO from source that’s been cloned from the GitHub [Photon OS repository](https://github.com/vmware/photon), using the [instructions](https://github.com/vmware/photon/blob/master/docs/build-photon.md) found on the GitHub repo, using the [scripted installation](https://github.com/vmware/photon/blob/master/docs/kickstart.md) feature added in Tech Preview 2, or [boot Photon OS over a network](https://github.com/vmware/photon/blob/master/docs/PXE-boot.md), using PXE. These options are beyond the scope of this document. If you’re interested in these methods, follow the links provided above. 

## Installing Photon OS on VMware Fusion or VMware Workstation
This document will cover both installation by importing the Photon OS OVA and installation from the Photon OS ISO. 
Creating a Photon OS VM by Importing the OVA
Using the OVA is the easiest way to create a Photon OS VM. Once you’ve downloaded the OVA, open VMware Fusion and select, “Import …” from the File menu. This will open the “Choose an Existing Virtual Machine” wizard. Use the “Choose File …” button to locate and select the Photon OS OVA.
Note: The “Import” operation is specific to Fusion. For Workstation users, simply double-clicking on the OVA will start the import. 

![](https://cloud.githubusercontent.com/assets/11306358/9568017/03fc4706-4f04-11e5-811e-261e42c5cad7.jpg)

Click “Continue” and provide the name and storage location for your Photon OS VM. Clicking “Save” will immediately start the import process. 

![](https://cloud.githubusercontent.com/assets/11306358/9568287/b0a2c4a2-4f0a-11e5-9541-2ef88744dc6f.jpg)

Once the import is complete, you should get confirmation that the import was Finished and a summary of the settings for your Photon OS VM. As shown on the Finish screen, either click “Customize Settings” to change attributes of the VM or click “Finish.” 

![fusion4](https://cloud.githubusercontent.com/assets/11306358/9568016/03eca292-4f04-11e5-98ef-8e00c5c4b481.jpg)

Clicking “Finish” will immediately power on your Photon OS VM. Once the VM is booted, you will be presented with a login prompt. Because of limitations within OVA support on Fusion and Workstation, it was necessary to specify a default password for the OVA option. However, all Photon OS instances that are created by importing the OVA will require an immediate password change upon login. The default account credentials are:

`Username: root`
`Password: changeme`

As soon as you enter these credentials, you will be forced to create a new password by entering the new password twice before you can access the shell prompt.

![fusion5](https://cloud.githubusercontent.com/assets/11306358/9568020/04478130-4f04-11e5-9dbb-fbf1ff1c9601.jpg)
 
## Installing Photon OS on VMware Fusion from an ISO Image	
With the latest Photon OS ISO image downloaded into a folder of your choice, Open VMware Fusion and Select “File->New.” The following screen will appear: 

![fusion6](https://cloud.githubusercontent.com/assets/11306358/9568021/044d4458-4f04-11e5-973a-2237f9c796ce.jpg)

Double click on the “Install From disk or image” option from the left hand side of the screen. Either drag the “photon-1.0TP2.iso” file from the folder where you’ve saved it onto the “Create New Virtual Machine” window or click the “Use another disc or disc image …” button and navigate to where you’ve saved the Photon OS ISO. The screen should look similar to the following:- 

![fusion7](https://cloud.githubusercontent.com/assets/11306358/9568022/0478527e-4f04-11e5-86c3-262140357838.jpg)

Select the “photon-1.0TP2.iso” file, by clicking on it and ensuring that it is highlighted; then, click “Continue.”  You will now be prompted for the selection of the Operating System to be used to create the Virtual Machine.  

First, select “Linux,” in the left panel, then, select “Other Linux 3.x kernel 64bit,” in the right-hand column as shown below: 

![fusion8](https://cloud.githubusercontent.com/assets/11306358/9568055/b291b12a-4f04-11e5-9056-4d7a6810b11f.jpg)

Click Continue.  Before finishing the Photon Virtual Machine Creation, we strongly recommend that you customize the virtual machine and remove any unwanted devices that are not needed for a container runtime environment.  
 
To remove un-necessary devices, from the screen shown below, select “Customize Settings”

![fusion9](https://cloud.githubusercontent.com/assets/11306358/9568059/b2ebcdf4-4f04-11e5-98fa-7c969ce1f512.jpg)

First, choose a name for your Virtual Machine and the folder into which you would like to create the Virtual Machine.  If the default folder of “Virtual Machines” is acceptable, click – “Save”.  

![fusion10](https://cloud.githubusercontent.com/assets/11306358/9568057/b2b346a0-4f04-11e5-9a73-1a142d69fdc9.jpg)

The virtual machine will be created and a new screen will appear, as shown below, that will allow virtual hardware customization to the new virtual machine: 

![fusion11](https://cloud.githubusercontent.com/assets/11306358/9568056/b2ae65f4-4f04-11e5-8422-522f61a9f765.jpg)

It is our recommendation that the following components are removed, since they’re not used by Photon OS:
* Select “Sound Card” and un-tick the “Connect Sound Card” Option and then select “Show All”
* Select “Camera” and press the “Remove Camera” button in the bottom left hand corner and then select “Show All”
* Select “Printer” and press the “Remove Printer Port” button in the bottom left hand corner and then select “Show All”
* Select “USB & Bluetooth” and un-tick the “Share Bluetooth devices with Linux” setting and then select “Show All”
* Select “Display” and un-tick the “Accelerate 3D Graphics” option and then select “Show All”
* Select “Advanced” and tick the “Pass Power Status to VM” option and then select “Show All”

Now that we have removed the un-necessary components we can now optimize the compute resources available to the Photon Virtual Machine.  Container Runtime resources should be adjusted to align with the size of containers running inside them. For the purpose of testing and education we recommend the following settings as a minimum: 

Please Note: Starting with Photon OS Tech Preview 2, the VM's memory must be set to at least 500 MBs for a successful install from an ISO image

![fusion12](https://cloud.githubusercontent.com/assets/11306358/9568058/b2cefaa8-4f04-11e5-96c6-1e65eacf888a.jpg)

Please Note:  Ensure that “Enable Hypervisor Applications in this Virtual Machine” under the “Advanced” Dropdown is de-selected, as this is not supported in a Container Runtime Environment.

At this stage we have now made all the necessary customizations and we are ready to begin the installation process. Return to the Fusion main menu, select the Photon OS Virtual Machine and press the “Play” button to power on the host and start the installation.
Within a few seconds the Photon OS Installer Boot Menu will appear.

![fusion13](https://cloud.githubusercontent.com/assets/11306358/9568060/b2f5dd12-4f04-11e5-89e4-26d69c1b563c.jpg)

Select – “Install” to proceed. 

![fusion14](https://cloud.githubusercontent.com/assets/11306358/9568061/b3191138-4f04-11e5-9ffd-f3d6ad55dab7.jpg)

After you accept the EULA, the Installer will detect one disk, which should be the 8GB volume configured as part of the virtual machine creation. Select the disk and press enter.  You will be prompted to confirm it is okay to erase the entire disk, select “Yes” to accept and proceed with the installation.
You will now be presented with five installation options:

![fusion15](https://cloud.githubusercontent.com/assets/11306358/9568062/b33600cc-4f04-11e5-9cac-b1164765af95.jpg)

Each install option provides a different runtime environment, depending on your requirements:
* Photon Micro: Photon Micro is a completely stripped down version of Photon that can serve as an application container, but doesn’t have sufficient packages for hosting containers. This version is only suited for running an application as a container. Due to the extremely limited set of packages installed, this might be considered the most secure version. 

* Photon Minimal: Photon Minimum is a very lightweight version of the container host runtime that is best suited for container management and hosting. There is sufficient packaging and functionality to allow most common operations around modifying existing containers, as well as being a highly performant and full-featured runtime. 

* Photon Full: Photon Full includes several additional packages to enhance the authoring and packaging of containerized applications and/or system customization. For simply running containers, Photon Full will be overkill. Use Photon Full for developing and packaging the application that will be run as a container, as well as authoring the container, itself. For testing and validation purposes, Photon Full will include all components necessary to run containers. 

* Photon OSTree Host: This installation profile creates a Photon OS instance that will source its packages from a central rpm-ostree server and continue to have the library and state of packages managed by the definition that is maintained on the central rpm-ostree server. Use Photon OStree Hosts when you are interested in experimenting with the concept of a centrally authored and maintained OS version. This concept of treating the OS as a versioned, atomic entity can simplify lifecycle and security management at scale. 

* Photon OSTree Server: This installation profile will create the server instance that will host the filesystem tree and managed definitions for rpm-ostree managed hosts created with the “Photon OSTree Host” installation profile. Most environments should need only one Photon OSTree Server instance to manage the state of the Photon OSTree Hosts. Use Photon OSTree Server when you are establishing a new repository and management node for Photon OS hosts.  

For the purposes of this how-to guide, select option 2, “Photon Minimal.”  Once this selection is highlighted, press the Enter key on your keyboard.

You will now be prompted for a hostname. Photon OS will prepopulate a randomly generated, unique hostname; you can either use this suggestion or enter your own hostname, as shown in the screenshot below:

![fusion16](https://cloud.githubusercontent.com/assets/11306358/9568063/b33b61f2-4f04-11e5-9458-8b161645c723.jpg)

After selecting a hostname and pressing “Enter,” you will be prompted to first enter and, then, confirm the system root password

*Note: Photon OS will not permit commonly used dictionary words to be set as a root password.*

After confirming the password, the installation process should begin.
Installation times will vary based on system hardware and installation options, but most installations complete in less than one minute. Once the install is complete you will get a confirmation prompt on the screen stating “Congratulations, Photon has been installed in xx secs, Press any key to continue to boot…”  - Press any key and the virtual machine will reboot into Photon OS.

![fusion17](https://cloud.githubusercontent.com/assets/11306358/9568064/b34e66a8-4f04-11e5-99ad-6a50e7415a87.jpg)

As the initial boot process begins, you will see the Photon splash screen before you are taken to a login prompt.

![fusion18](https://cloud.githubusercontent.com/assets/11306358/9568065/b36cc1a2-4f04-11e5-83c3-f2b47aab5637.jpg)

At the login prompt, enter “root” as the username and provide the password chosen during the installation. 

You have now successfully setup Photon OS and are ready to use your container runtime environment.

# Installing a Containerized Application to Help Demonstrate Capability
Now that you have your container runtime environment up and running, you may be wondering, “what can I do now?” A command prompt is not the most exciting!  To help to demonstrate the ease in which you can deploy a containerized application, we will showcase how you can quickly get a Web Server up and running.
For this example, we will use the popular open source Web Server Nginx. The Nginx application has a customized VMware package and published as a dockerfile and can be downloaded, directly, through the Docker module from the Docker Hub.

To run Docker from the command prompt, enter the command below to initialize the docker engine:

`systemctl start docker`

To ensure Docker daemon service runs on every subsequent VM reboot, enter:

`systemctl enable docker`

Now the Docker daemon service is running, it is a simple task to “pull” and start the Nginx Web Server container from Docker Hub.  To do this, type the following command:

`docker run -d -p 80:80 vmwarecna/nginx`

This will then pull the Nginx Web Server files and appropriate dependent containers to ensure this containerized application can run.  You will see a screenshot similar to below, as the container and dependencies are downloaded and the container is prepared to run:

![fusion19](https://cloud.githubusercontent.com/assets/11306358/9568066/b3950dd8-4f04-11e5-9333-ac0551a22ace.jpg)

Once “docker run” process is completed, you will be returned to the command prompt.  You now have a fully active website up and running through typing just a single command within Photon OS using containers.
To test that your Web Server is active, we need to get the IP address of the Photon OS Virtual Machine. To get the IP address, enter the following command ifconfig. This will now display a list of adapters connected to the virtual machine.  Typically, the web server daemon will be bound on “eth0.”  
 
Start a browser on your host machine and enter the IP address of your Photon OS Virtual Machine.  The following screen will appear and that will show that your web server is active: -

![fusion20](https://cloud.githubusercontent.com/assets/11306358/9568067/b3b6e278-4f04-11e5-93f6-de8383530518.jpg)

You can now run any other containerized application from Docker Hub or your own containerized application within Photon OS.

**We hope you enjoy using Photon OS as much as we enjoy creating it!**
