# What is OSTree? How about RPM-OStree?

OSTree is a tool to manage bootable, immutable, versioned filesystem trees. It is very good at replicating reliably and efficiently a complete filesystem tree. Unlike traditional package managers like rpm or dpkg that that know how to install, uninstall, configure packages, OSTree has no knowledge of the relationship between files. When you add rpm on top of OSTree, it becomes RPM-OSTree, meaning a filetree replication system that is also package-aware. 
The idea behind it is to use a client / server architecture to keep your Linux installed machines (physical or VM) in sync with the latest bits, in a predictable and reliable manner. To achieve that, OSTree uses a git-like repository that records the changes to any file and replicate them to any subscriber.
A system administrator prepares the packages and other configuration on a server box, composes a tree that the host machines will download and then upgrade whenever a new change has been committed.
You may read more about OSTree [here](https://wiki.gnome.org/Projects/OSTree).

# Photon with RPM-OStree
Photon takes advantage of RPM-OSTree and offers several installation choices:
* RPM-OSTree server - used to compose customized Photon OS installations and to prepare updates.
* RPM-OSTree host connected to a default online server repository exposed via http on bintray, maintained by VMware Photon OS team, where future updates will be published. This will create a minimal installation profile, but with the option to self-upgrade.
* RPM-OSTree host connected to a custom server repository. It requires a Photon RPM-OSTree Server installed previously.


