## Getting Started
# Using Project Photon on VMware vSphere 5.5 & 6
## What is Project Photon?
Project Photon is a tech preview of an open source, Linux container host runtime optimized for vSphere. Photon is extensible, lightweight, and supports the most common container formats including Docker, Rocket (rkt) and Garden. 

Project Photon includes a small footprint, yum-compatible, package-based lifecycle management system, and will support an rpm-ostree image-based system versioning.

When used with development tools and environments such as VMware Fusion, VMware Workstation, HashiCorp (Vagrant and Atlas) and production runtime environment (vSphere, vCloud Air), Photon allows seamless migration of container based Apps from development to production.  

## Introduction
This  document explains how  to  get  started  using Project Photon as  a  runtime  environment  for  Linux  containers  by  running Project Photon as a virtual machine on VMware vSphere.  This guide will provide step-by-step instructions on how to download Project Photon,  provide  details  of  the  various  install  options  and  provide  a  walkthrough  of  installing  the  full Project Photon distribution. 

Once Project Photon is installed, this guide will also provide instructions on how to demonstrate how simple it can be to deploy a containerized application with Docker and will highlight the installation of a web server simply by running one command!

## Photon Install - Prerequisites
In order to install and start using Project Photon with VMware vSphere the following pre-requisites must be satisfied: 
Either  download  the  latest Photon ISO  from [here](https://vmware.github.io/photon) or clone  the GitHub  Photon  repository and build the ISO using the instructions found on the [GitHub repo](https://github.com/vmware/photon/blob/master/docs/build-photon.md). 

This guide is based on the VMware vSphere 6.  Our recommendation is to always use the latest version; although, vSphere 5.5 onwards  should  work  as  advertised.  Keep  in  mind,  that Photon is  being  released,  initially,  as  a  tech  preview – as  such, should you encounter any issues, please let us 
know in the [Project Photon Issue Tracker](https://github.com/vmware/photon/issues). 

Also, follow us @VMwarePhotonfor news and updates. 

## Installing Photon from an ISO Image
Once the ISO image uploaded to a datastore attached to the host on which you’ll create the Photon VM, create a new virtual machine with the following settings:
Select  a compatibility  level for your VM, as shown below. Photon doesn’t require any particular compatibility, but VMware recommends that you choose the newest available for your release of vSphere.

![Select vSphere Compability](https://cloud.githubusercontent.com/assets/11306358/8112951/bacbfe30-1030-11e5-9da7-6f5dec45742f.JPG)

For Guest OS Family choose “Linux”, for Guest OS Version choose “Other 3.x Linux (64-bit)”. 

![Select Guest OS](https://cloud.githubusercontent.com/assets/11306358/8112950/baca3fd2-1030-11e5-8bb5-4ed95a646668.JPG)

The recommended virtual hardware settings for your Photon VM are heavily dependent upon container load you intend to run within Photon. To start, we recommend 2 vCPU, 384MB memory, 20GB hard disk.  Any unwanted devices should be removed. Be sure to mount the Photon ISO on the CD/DVD Drive and click Connect At Power On.

![Virtual Hardware Settings for Photon](https://cloud.githubusercontent.com/assets/11306358/8112948/bac6cdca-1030-11e5-9230-3f3390d90e26.JPG)

To summarize,these are the settings we recommend as a starting point for your Project Photon container runtime host:
Thin provisioned, hardware compatibility: ESXi 6.0 and later (VM version 11)

![Photon Virtual Machine Summary](https://cloud.githubusercontent.com/assets/11306358/8112949/bac9ee4c-1030-11e5-9f87-930a9041304e.JPG)

Power on the Virtual Machine and, within a few seconds, the Project Photon Installer Boot Menu will appear. Download and install the VMware Remote Console if you do not have it already, otherwise click Launch Remote Console to interact with the installer.

![Launching Photon Remote Console](https://cloud.githubusercontent.com/assets/11306358/8112947/bac6246a-1030-11e5-8ce6-4a360099ac1b.JPG)

Select Install to Proceed.

![Starting Photon Installation](https://cloud.githubusercontent.com/assets/11306358/8112945/bab7d39c-1030-11e5-9606-9aa2759f50fd.JPG)

If you've followed this guide, the Installer will detect one disk, which is the 20GB disk configured as part of the virtual hardware setup, select the disk and press Enter. 

![Selecting Photon Installation Disk](https://cloud.githubusercontent.com/assets/11306358/8112959/bada3950-1030-11e5-99c7-2ca8c8e045a4.JPG)

You will be prompted to confirm that it is okay to erase the entire disk; select “yes” to accept and proceed with installation.

You will now be presented with four installation options. 

![Photon Installation Options](https://cloud.githubusercontent.com/assets/11306358/8112957/bad743bc-1030-11e5-9ed4-ee8ac7b927a1.JPG)

Each install option provides a different runtime environment for different requirements and usage:

* Photon OS (Micro): Photon Micro is a completely stripped down version of Photon that can serve as an application container, but doesn’t have sufficient packages for hosting containers. This version is only 
suited  for  running  an application as a container. Due to the extremely limited set of packages installed, this might be considered the most secure version.
* Photon Container OS (Minimum): Photon Minimum is a very lightweight version of the container host runtime that is best suited for container management and hosting. There is sufficient packaging and functionality to allow most common operations around modifying existing containers, as well as being a highly-performant and full-featured runtime. 
* Photon Full OS (All): Photon Full includes several additional packages to enhance the authoring and packaging of containerized applications and/or system customization. For simply running containers, 
Photon Full will be overkill. Use Photon Full for developing and packaging the application that will be run as a container, as well as authoring the container, itself. For testing and validation purposes, 
Photon Full will include all components necessary to run containers. 
* Photon Custom OS: Photon Custom provides complete flexibility and control for how you want to create a specific container runtime environment. Use Photon Custom to create a specific environment that might add incremental & required functionality between the Micro and Minimum footprints or if there is specific framework that you would like installed.

For the purposes of this how-to guide, select “Option 3 – Photon Full OS (All)” this will install the most 
complete set of Photon packages. Once highlighted, press the Return key on your keyboard.

You will now be prompted for a hostname, as shown in the screenshot below: 

![Enter Photon Hostname](https://cloud.githubusercontent.com/assets/11306358/8112958/bad86b66-1030-11e5-8f38-54a1c4f76022.JPG)

Enter a hostname of your choosing and press “Enter”.  You will now be prompted for a root password: 

Select a password of your choosing. Photon will not prompt to verify the password, so take care entering it.  

![Enter Photon root Password](https://cloud.githubusercontent.com/assets/11306358/8112956/bad6fb1e-1030-11e5-88f7-ac8535f1bdf8.JPG)

If you have trouble with unintentional repeated characters in the Remote Console follow KB 196 (http://kb.vmware.com/kb/196) for a setting to apply to the Virtual Machine.  

Note: Photon will not permit commonly used dictionary words to be set as a root password. 

The installation process will now begin. Typically,a “Full” install will take approximately 30-90 seconds to complete; a minimal will take only 9-12 seconds and a micro as little as 7 seconds.  

![Photon Installation](https://cloud.githubusercontent.com/assets/11306358/8112955/bad4d316-1030-11e5-8381-78690037ec48.JPG)

Once the install is complete, you will get a confirmation prompt on the screen stating “Congratulations, Photon has been installed in xx secs, Press any key to continue to boot...”

![Photon Installation Complete](https://cloud.githubusercontent.com/assets/11306358/8112954/bad46dea-1030-11e5-8041-88c500cf2fdf.JPG)

Press any key and the installation will complete by rebooting the host and booting Photon, as shown in the following screenshot. As the initial boot process begins, you will see this final loading screen before you are taken to a root login command prompt: 

![Photon Boot Screen](https://cloud.githubusercontent.com/assets/11306358/8112953/bad03dec-1030-11e5-9570-ae5c47832549.JPG)

At the command prompt enter “root” as your user and you will be prompted for you root password. 
 
You have now successfully setup Project Photon and are ready to use your container runtime environment.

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
