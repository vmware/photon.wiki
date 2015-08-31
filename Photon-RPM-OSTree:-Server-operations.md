Now that we have a Photon RPM-OSTree server up and running (if not, see how to [[install|Photon-RPM-OSTree:-Installing-a-server]] one), we will learn how to provide the desired set of packages as input and instruct rpm-ostree to compose a filetree, that will result in creation (or update) of an OSTree repo.   
The simplest way to explain is to take a look at the files installed by the Photon RPM-OSTree server during setup.  
```  
root [ ~ ]# cd /srv/rpm-ostree/
root [ /srv/rpm-ostree ]# ls -l
total 16
-rw-r--r-- 1 root root 7356 Aug 28 19:06 ostree-httpd.conf
-rw-r--r-- 1 root root 1085 Aug 28 19:06 photon-base.json
lrwxrwxrwx 1 root root   28 Aug 28 19:06 photon-ostree.repo -> /etc/yum.repos.d/photon.repo
drwxr-xr-x 7 root root 4096 Aug 20 22:27 repo
```
### 7.1 JSON configuration file
How can we tell rpm-ostree what packages we want to include, where to get them from and how to compose the filetree? We pass this configuration into a JSON file. Let's take a look at photon-base.json used by the Photon OS team.  
```
root [ /srv/rpm-ostree ]# cat photon-base.json 
{
    "comment": "Photon Minimal OSTree",

    "osname": "photon",

    "ref": "photon/tp2/x86_64/minimal",

    "automatic_version_prefix": "1.0_tp2_minimal",

    "repos": ["photon"],

    "selinux": false,

    "initramfs-args": ["--no-hostonly"],

    "bootstrap_packages": ["filesystem"],

    "packages": ["glibc", "zlib", "binutils", "gmp", "mpfr", "libgcc", "libstdc++","libgomp",
                "pkg-config", "ncurses", "bash", "bzip2", "cracklib", "cracklib-dicts", "shadow",
                "procps-ng", "iana-etc", "readline", "coreutils", "bc", "libtool", "inetutils",
                "findutils", "xz", "grub2", "iproute2", "util-linux", "linux",
                "attr", "libcap", "kmod", "expat", "dbus", "file",
                "sed", "grep", "cpio", "gzip",
                "openssl", "ca-certificates", "curl",
                "systemd",
                "openssh", "iptables",
                "photon-release",
                "vim", "tdnf",
                "docker","bridge-utils",
                "dracut", "dracut-tools", "rpm-ostree", "nss-altfiles", "which"]
}
``` 
There are some mandatory settings, some optional. I'm only going to explain the most important ones.  
* **osname** and **ref** should be familiar, they have been explained in previous sections [[OSname|Photon-RPM-OStree:-Concepts-in-action#34-osname]] and [[Refspec|Photon-RPM-OStree:-Concepts-in-action#35-refspec]]. We tell rpm-ostree to compose a tree for osname=photon and branch ref=photon/tp2/x86_64/minimal.
* **packages** is the list of packages that are to be included, in this case, in the Minimal installation profile. But where are these packages located?
* **repos** is a multi-value setting that tells RPM-OSTree in what RPMS repositories to look for packages. In this case, it looks in the current directory for a "photon" repo configuration file, that is a .repo file starting with a [photon] section. There is such a file: **photon-ostree.repo**, that is in fact a link to **photon.repo** in /etc/yum.repos.d directory.
 
### 7.2 RPMS repo
RPM-OStree uses the same standard RPMS repositories, that yum installs from.
``` 
root [ /srv/rpm-ostree ]# ls /etc/yum.repos.d/
lightwave.repo  photon-iso.repo  photon-updates.repo  photon.repo

root [ /srv/rpm-ostree ]# cat /etc/yum.repos.d/photon.repo 
[photon]
name=VMware Photon Linux 1.0(x86_64)
baseurl=https://dl.bintray.com/vmware/photon_release_1.0_TP2_x86_64
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY
gpgcheck=1
enabled=1
skip_if_unavailable=True
```
In this case, `rpm-ostree` is instructed to download its RPMS from the bintray URL, that is the location of an online RPMS repo maintained by the WMware Photon OS team. To make sure those packages are genuine, signed by VMware, the signature is checked using the official public key.

So what's in an RPM repository? If we point the browser to https://dl.bintray.com/vmware/photon_release_1.0_TP2_x86_64, we can see there are three top directories:
* noarch - where all packages that don't depend on the architecture reside. Those may contain scripts, platform neutral source files, configuration.
* x86_64 - platform dependent packages for Intel 32 and 64 bits CPUs.
* repodata - internal repo management data, like a catalog of all packages, and for every package its name, id, version, architecture and full path file/directory list. There is also a compressed XML file containing the history of changelogs extracted from github, as packages in RPM format were built by Photon OS team members from sources.

Fortunately, to compose a tree, you don't need to download the packages from the online repository, unless there are some new ones or updated versions of them, added by the Photon team after shipping Technology Preview 2. A copy of the starter RPMS repository (as of the TP2 shipping date) has been included on the CD-ROM and you can access it.
```
root [ /srv/rpm-ostree ]# mount /dev/cdrom
root [ /srv/rpm-ostree ]# ls /mnt/cdrom/RPMS
noarch  repodata  x86_64
```
All you have to do now is to replace the `"repos": ["photon"]` entry by `"repos": ["photon-iso"]`, which will point to the RPMS repo on CD-ROM, rather than the online repo. In fact, that's precisely what the server installer does, to save time, bandwith and reduce to zero the risk of failure because of a networking issue. (This comes at the expense of increased size for the ISO).
```
root [ /srv/rpm-ostree ]# cat /etc/yum.repos.d/photon-iso.repo 
[photon-iso]
name=VMWare Photon Linux 1.0(x86_64)
baseurl=file:///mnt/cdrom/RPMS
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY
gpgcheck=1
enabled=0
skip_if_unavailable=True
```

### 7.3 Automatic version prefix
If you recall the filetree version explained earlier, this is where it comes into play. When a tree is composed from scratch, the first version (0) associated to the initial commit is going to get that human readable value. Any subsequent compose operation will auto-increment to .1, .2, .3 and so on.  
It's a good idea to start a versionning scheme of your own, so that your customized Photon builds that may get different packages of your choice don't get the same version numbers as the official Photon team builds, coming from VMware's bintray OSTree repository. There is no conflict, it's just confusing to have same name for different commits coming from different repos!  
So if you work for a company named Big Data Inc., you may want to switch to a new versionning scheme `"automatic_version_prefix": "1.0_tp2_bigdata"`.

### 7.4 Starting a fresh repo  


### 7.4 Branching  

### 7.5 Versionning  

### 7.6 Package addition, removal, upgrade  

### 7.5 Composing trees  

### 7.6 Filetree checkout  

[[Back to main page|Photon-RPM-OSTree:-a-simple-guide]] | [[Previous page|Photon-RPM-OSTree:-Installing-a-host-against-a-custom-server-repo]] 