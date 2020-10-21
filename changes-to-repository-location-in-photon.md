## Changes to the default repository location in Photon
Photon has made changes to its default repository location from bintray.com to packages.vmware.com.
Users can follow either of the following methods to adapt this change.
1. Update photon-repos rpm to latest
	$ _tdnf update photon-repos_   
2. Edit the .repo files under /etc/yum.repos.d to point to packages.vmware.com
	$ _cd /etc/yum.repos.d_     
	$ _sed -i 's/dl.bintray.com\\/vmware/packages.vmware.com\\/photon\\/$releasever/g' photon.repo photon-updates.repo photon-extras.repo photon-debuginfo.repo_

The artifacts published as part of Photon have been refreshed to point to the new repository location for 3.0 release. The latest ISO and ova can be downloaded from [this](https://github.com/vmware/photon/wiki/Downloading-Photon-OS#photon-os-30-revision-3-binaries) location.
