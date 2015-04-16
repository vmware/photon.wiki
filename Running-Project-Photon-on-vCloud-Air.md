## Introduction
Project Photon is a secure, fully-customizable container host optimized for the VMware platform. By following this guide, you will be able to deploy it within your organization’s vCloud Air Application Catalog.

## Prerequisites
Prior to starting, it is expected that you have a vCloud Air Account. If your organization doesn’t already have one, you may register for an On Demand Account [here](http://vcloud.vmware.com/service-offering/virtual-private-cloud-ondemand).

## Downloading Project Photon

For the purpose of this, the quickest way is to download the ISO directly from [here](https://dl.bintray.com/vmware/photon/iso/1.0/x86_64/latest/photon.iso)

## Creating a Project Photon vApp on vCloud Air
A catalog item is a common repository for applications that can be deployed within your vCloud Air Organisations. It contains not only ISO’s, but also virtual machines, and collectively vApps that also encompass Network Topologies.

1. Login to vCloud Air – http://vca.vmware.com/ and then select the appropriate VDC.

	![select vdc](https://cloud.githubusercontent.com/assets/7535071/7181035/9a11c48a-e48a-11e4-9306-6409acd9f543.jpg)

2. Once inside your vCloud Air virtual datacenter select _**Manage Catalogs in vCloud Director **_ on the far right of screen.

	![manage catalogs](https://cloud.githubusercontent.com/assets/7535071/7181065/e423cfa0-e48a-11e4-8fdd-56d1a817749b.jpg)

3. Select the **_Media & Other**_ tab and _**_**upload the Project Photon ISO which you have downloaded in the previous step, by clicking on the upload icon.

4. From your this page, Select “My Cloud” on the navigation bar, followed by  so that we can start creating your Project Photon vApp.
	![my cloud](https://cloud.githubusercontent.com/assets/7535071/7181322/28264eec-e48d-11e4-9b78-d2dd3c059864.jpg)

5. Click the `Build New vApp button` 
	![image](https://cloud.githubusercontent.com/assets/49066/6956716/46d3dd64-d93e-11e4-823a-ca3fd5a19349.png)

6. Define the Name, Runtime lease and storage lease values as desired.

	![name and location](https://cloud.githubusercontent.com/assets/7535071/7180035/0e4bc1de-e481-11e4-847f-d518762878b2.jpg)

7. Select the “New Virtual Machine” button

	![click new vm](https://cloud.githubusercontent.com/assets/7535071/7179968/6512637a-e480-11e4-9278-755ecf3fa2e2.jpg)

8. Name the Virtual Machine (note that the hostname will inherit this value), set the _Operating System Family _to **Linux ** and the _Operating System_ to **Other Linux (64-bit)**. Set the desired CPU configuration, amount of memory and disk space needed as needed. When the dialog box closes, be sure to hit the Next button to proceed.

	![new vm](https://cloud.githubusercontent.com/assets/7535071/7179904/d9f2d0a4-e47f-11e4-860e-4cd6594fa776.jpg)
_Note: VMware recommends at least 2CPU cores & 384MB of RAM for Photon, with additional memory recommended depending on the number and size of your containers. _

9. Select your desired Storage Policy

	![storage policy](https://cloud.githubusercontent.com/assets/7535071/7179879/a9e768c0-e47f-11e4-98d2-4d584b0f4838.jpg)

10. For this example we will connect the Project Photon VM directly to the routed org network to simplify the required NAT rules to access our application. In your environment, configure the networking as appropriate for the desired connectivity within your vCloud Air environment. Be sure to change the IP Assignment to DHCP, as the currently shipping version of VMware Tools in Photon does not support guest customisation. This limitation means that selecting IP Pool settings will not provide an IP address to the VM. Once you have completed this step, click the Finish button. 

	![configure network](https://cloud.githubusercontent.com/assets/7535071/7179636/60780f84-e47d-11e4-895c-5bd846227b78.jpg)

11. Back on your My Cloud screen, double click your Photon vApp

	![doubleclick](https://cloud.githubusercontent.com/assets/7535071/7179709/e8ce2af8-e47d-11e4-96ed-f9e89aaa1ae7.jpg)

12. Right click the Project Photon VM and select “Insert CD/DVD from Catalog…” 

	![insert media](https://cloud.githubusercontent.com/assets/7535071/7180316/f58d95fc-e483-11e4-8513-72211c2ce9ba.jpg)

13. Select the Project Photon ISO file and click `Insert`.

	![insert cd](https://cloud.githubusercontent.com/assets/7535071/7179634/6077afee-e47d-11e4-808a-ab28c5db00a4.jpg)

14. Once the CD is inserted (note that the CD icon changes to blue) click on the Start button.

	![power on](https://cloud.githubusercontent.com/assets/7535071/7179639/607e5786-e47d-11e4-929a-626ee733b9b1.jpg)

15. Follow the on-screen instruction and install Project Photon 

	![install](https://cloud.githubusercontent.com/assets/7535071/7181897/306cfc8c-e491-11e4-83f7-a82a0598ce5c.jpg)

16. Once the installation is complete, eject the media and return to your My Cloud page. Right click your vApp and select `“Add to Catalog…”`
 
	![add to catalog](https://cloud.githubusercontent.com/assets/7535071/7179637/60787b86-e47d-11e4-9ded-b8d4087087b5.jpg)

17. Select the Catalog to add the Project Photon vApp to, ensure that “Make identical copy” is selected and then click OK.    
	
	![add to catalog detail](https://cloud.githubusercontent.com/assets/7535071/7180380/85760122-e484-11e4-8f69-8f0ccbf9faa9.jpg)

## Getting Containers Running with Project Photon
Now that you’ve created a Project Photon vApp in your catalog, you must deploy a vApp from the catalog entry to create a container host and, then, launch containers. 

1. Login to vCloud Air - https://vca.vmware.com/ and select your virtual datacenter.
	![select vdc](https://cloud.githubusercontent.com/assets/7535071/7181035/9a11c48a-e48a-11e4-9306-6409acd9f543.jpg)

2. To deploy your Project Photon vApp, click “Add One”.
	
	![add one](https://cloud.githubusercontent.com/assets/7535071/7181508/9e60f430-e48e-11e4-879e-91f917bf6be8.jpg)

3. Select Project Photon from your catalog (not the public VMware catalog).   
	
	![select photon](https://cloud.githubusercontent.com/assets/7535071/7181510/9eabd8a6-e48e-11e4-8e2f-ba3010bc121e.jpg)

4. Enter a name for the vApp, a name for the computer and then click “Deploy This Virtual Machine”.       
	![names](https://cloud.githubusercontent.com/assets/7535071/7181548/f41b8840-e48e-11e4-9240-0d7a40d59cee.jpg)

5. After a few moments you will see a notification that your virtual machine has been successfully created. Select the Project Photon virtual machine, and then click the Power On button.

	![power on vapp](https://cloud.githubusercontent.com/assets/7535071/7181615/680a2fcc-e48f-11e4-94ae-615ffcb43707.jpg)

6. We will need to get the IP of the VM in order to configure the NAT rule(s), so click into your VM, and then select the Networks tab. Make note of both the Virtual Machine IP and the Gateway IP.            
	
	![network details](https://cloud.githubusercontent.com/assets/7535071/7182069/540529ac-e492-11e4-941c-0ef92539fc60.jpg)

7. Select the appropriate gateway for your virtual datacenter.

	![image](https://cloud.githubusercontent.com/assets/49066/6956806/2c5105c4-d93f-11e4-8b5d-96f9852ce20c.png)

8. Create a new Destination NAT rule. 

	![image](https://cloud.githubusercontent.com/assets/49066/6956808/31e5f382-d93f-11e4-91a8-0c180d846624.png)

9. Configure the NAT rule as follows to enable SSH access to your VM. Use the IP address details noted in step 6.  

	![ssh nat rule](https://cloud.githubusercontent.com/assets/7535071/7182139/cd5a9f12-e492-11e4-8d4e-1b4523fa9021.jpg)

10. Create another Destination NAT rule and configure it for HTTP access to your application. Use the IP address details noted in step 6. 

	![http nat](https://cloud.githubusercontent.com/assets/7535071/7182140/cda24dee-e492-11e4-8385-8a9684cc1e8c.jpg)

### Enable HTTP access to your Project Photon instance running on vCloud Air
Configure HTTP (Port 80) access on the Edge Gateway that is responsible for the Project Photon traffic. Now, record the External IP (Home > Gateways Tab) that you’re exposing for Project Photon from the Gateway IP.

## Run the Docker container
Start the Docker service so that it is enabled at boot time:
`$ systemctl enable docker && systemctl start docker`
Now to bring up a Docker container with Nginx simply run:
`$ docker run -p 80:80 vmwarecna/nginx`
Then navigate your browser to the recorded IP from the previous step, and you should see a fresh Nginx installation and welcome screen.

![image](https://cloud.githubusercontent.com/assets/49066/7112367/52982e80-e20c-11e4-8eee-0ea176435bdc.png)